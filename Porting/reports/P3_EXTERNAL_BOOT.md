# P3 SD / USB 外置启动方案 — TB-J716F

只读源码/DTB 审计 + 离线介质制作。未在设备上执行，未写设备。结论：**外置 ESP 方案本身成熟（SD 优先、USB 备用），OpenABL 代码支持 SD/External 与 USB 卷筛选；但真机能否启动取决于两个未证点——SD 侧 SM8250 SDCC 运行时图案是否命中 J716F XBL、USB 侧 VBUS 驱动路径是否匹配（SCHG PMIC1 vs PM8150B SMB5/boost）——并受 OpenABL 签名层 BLOCKED 约束。原厂 ABL 不具备外部 EFI 加载入口（见 P3_STOCK_ABL_EFI）。**

## 1. 已确认

### SD（SDCC 初始化与 DTB）
- OpenABL SDCC 通用补丁全芯片运行（SM8250 构建 `FEATURES=''`，`Efi/Quirks.c:36` SM8250=356；XPC 列表 `:311-313` 含 356；`WantsXpc` `:316-326`）；`QuirksSdccUhs`（`:1322-1446`）在菜单 `Early()`（`Menu/Main.c:1003`、`983-1028`）调用。
- 补丁行为：`Acmd41Sites()`（`:333-367`）扫固件代码 ACMD41 S18R `movk` 签名（最多 16 处）并替换为 S18R clear + XPC set（日志 `sdcc: site N @0x... -> patched (S18R clear, XPC set)` 或 `sdcc: no ACMD41 site found, signature does not match this firmware build`）；ACMD41 重试 200→800（`TriesWords` `:428-485`）；槽速度设 high speed（`SpeedSelects` `:499-535`）并有无卡回退（`SpeedFallback` `:559-594`）；命中即 `QuirksSignalSdDetect()` 触发 SdccDxe 重新检测（`:278-282,1428-1439`）。`QuirksPrepareStorage`（`:1757-1769`）刷新可移动槽、触发检测、`QuirksConnectAll`（`:1713-1723`）。
- SM8250 专属 FAT cache quirk（`QuirksFatCache` `:1620-1711`，限制 FAT GroupMask 防越界）与 GPT clobber 抑制（`QuirksGptClobber` `:1544-1599`）。
- 启动源与卷分类：`Core/BootDecision.c:61-91` 设备路径 `MSG_USB=5/15`→Usb+External、`MSG_SD=26`→External；`Efi/Files.c:764-837` 遍历 SimpleFileSystem 卷并按 BootSource 筛选；`BootSourceAllows`（`BootDecision.c:109-130`）：`USB`→Medium.Usb、`SD`→External&&!Usb、`AUTO`→!Medium.Usb、`AltVolumeBoot` 任意外部；`BootSourceSelect`（`:147-172`）AUTO 非 Alt 时内部排前。菜单 `Boot source` 设置默认 AUTO（`Core/Settings.c:60-71`）；`AltVolumeUp` 默认 0；`Uefi/MenuHost.c:89-113` 若 BootSource=USB 而 ABL 未报 USB_HOST 则回退 AUTO；`AltVolumeBoot = BootSource==Alt && Key==SCAN_UP||HOME`（`BootDecision.c:20-47`）；`Menu/Main.c:897-933` Alt 跳过 Android、USB 时先 `UsbHostOn`（`:522-539,734-738`）。**默认 AUTO 无 USB host 拉起，SD 为 External 卷；USB 需 BootSource=USB 或 AltVolumeUp。**
- 原厂 DTB/DTBO：项目文档确认外置 microSD（`docs/project/DEVICE.md:41` 最大 1TB、`HARDWARE-INVENTORY.md:22`）。Base `dtb_0.dts`：alias `sdhc2=/soc/sdhci@8804000`（:26）；`sdhc_2: sdhci@8804000` `qcom,sdhci-msm-v5`、bus-width 4、SDR12…SDR104，**`status="disabled"`**（:3692-3718）。11 个 dtbo 中 10 个把 `sdhc_2` 覆盖为 `status="ok"`；含 `lenovo,hardware_info` 的 Lenovo 变体为 dtbo_1/3/5，三者 `sdhc_2` overlay 一致：`vdd/vdd-io-supply`、pinctrl、`cd-gpios TLMM 0x4d`、`pwr-gpios TLMM 0x74`、`status="ok"`（如 dtbo_1:8944-8959）。CDP 等参考板 overlay 亦 enable（`cd-gpios` 属性略异）。microSD 物理槽与控制器配置 CONFIRMED；但 J716F 实机最终选中的 overlay（候选 Lenovo dtbo_1/3/5）与 XBL `SdccDxe` 是否已启/热插行为未实机确认。
- 关键未证点：SM8250 SDCC 补丁依赖运行时扫描 XBL `SdccDxe` 指令图案；**J716F 的 XBL 构建是否命中图案未知**（未命中仅打日志 no ACMD41 site found，功能不生效），需真机 `sdcc:` 日志确认；本轮未改码。

### USB（Host/DWC3/VBUS/卷识别）
- 原厂 base DTB：`usb0 ssusb@a600000` `qcom,dwc-usb3-msm` + `dwc3@a600000` `snps,dwc3`、`dr_mode="drd"`、`maximum-speed="super-speed-plus"`（:15278-15322）；另有 `usb1 ssusb@a800000`（:15400）。DWC3 基址与 OpenABL SM8250 回退 `0x0A600000` 一致（`Core/UsbHostRegs.c:69-73`；XHCI window 1 MiB）。
- OpenABL host 栈：SM8250 用 XBL 自带 host 栈（非 bundled，`:89-92`），需 `UsbConfig` 协议；`Run`（`Efi/UsbHost.c:1143-1289`）先 `BoardVbus(TRUE)`+200ms，再配置/启动控制器；`WaitForDrive`（`:1027-1091`）每 500ms 打 `PORTSC`/`UsbIo`，2000ms 无连接放弃，有 UsbIo 后最多等 6000ms 文件系统；失败 `RevertToDevice`；`UsbFilesystemPresent`（`:421-448`）要求 SimpleFileSystem 设备路径 Type3/SubType5；USB 源仅接受 `Medium.Usb`。
- **VBUS 路径差异（头号风险，未证）**：OpenABL `BoardVbus`（`Efi/UsbHost.c:772-783`）对 SM8250 固定 `SchgSetOtg(TRUE, USB_HOST_SCHG_PMIC_INDEX_8250=1, On, Log)`（`Core/UsbHostRegs.h:100`），`Given=TRUE` 绕过 `GetChargerPmicIndex` 查询（`SchgSetOtg` `:455-526`；仅 revision==0x10011 且非 Given 才查询）；SCHG revision 门槛 `0x1000B…0x10027`（`UsbHostRegs.h:92-100`）；日志覆盖 `SCHG revision`、`ConfigOtg`、`SetOtgILimit 500 mA`、`EnableOtg(... PMIC 1)`、`OTG status`、`UsbConfig revision`、`host core/base 0x...`、`t=... PORTSC ... UsbIo`、`a USB filesystem after %u ms`。
- 原厂板级 VBUS 证据：PMIC 在 dtbo。所有 11 个 dtbo 含 `qcom,pm8150b@2` 与 `qcom,qpnp-smb5`；Lenovo 变体（dtbo_1/3/5）：`pm8150b@2` SPMI reg `<0x02 0x00>`、`pm8150b_charger: qcom,qpnp-smb5`（`qcom,boost_en` PM8150B gpio2）、`smb5_vbus`、`pm8150b_pdphy vbus-supply=<&smb5_vbus>`、`extcon = <&pm8150b_pdphy>, <&eud>`（dtbo_1:317-533,1789-1793）。项目文档 `docs/operations/POWER.md:14-16`：USB-C 角色/PD 用 **PM8150B Type-C+TCPM**，外部 5V boost 为 `j716f_usb_vbus_boost`（**PM8150B gpio2**），M37–M40 已验；`POWER.md:195`/`CURRENT.md:40` 明确 OTG/host/DP 未测。
- 差异：OpenABL 经 XBL PMIC SCHG `EnableOtg(PMIC 1)` 开 VBUS；J716F 板级证据指向 **PM8150B（SID2）SMB5 + boost gpio2**，不是 PMIC1 SCHG；XBL `UsbConfig`/`SCHG` revision 与映射未证。**未改任何 PMIC index/代码**；需真机日志先取证（EnableOtg 状态、PORTSC、UsbIo、a USB filesystem）。

### 外置测试介质（P3-4 共用）
- `j716f-esp.img`（128 MiB，SHA256 `c9e30471…4dfd`）：GPT+FAT32 ESP，同时可用于 SD 卡/USB 盘；含 `\EFI\BOOT\BOOTAA64.EFI`（生产 Image `cf826750…`）、`\linux\Image`、`\initrd\probe-initrd.cpio.gz`（探针，不碰内部存储，打印标记后 poweroff）、`\dtbs\qcom\sm8250-lenovo-j716f.dtb`（`082e7baa…`）、`\loader\loader.conf`、`\loader\entries\j716f-probe.conf`（BLS Type1，含 console/earlycon/log marker options）、`\README-P3.txt`。
- 写入：整卡/整盘 offset 0（`dd if=j716f-esp.img of=/dev/sdX bs=4M conv=fsync`，勿写分区节点）。OpenABL 菜单 `Boot source`=SD card/USB，或 `Volume up at boot`=Linux (external) 且按住 VolUp 冷启。生产使用须换真实 initramfs 与 root/cmdline（探针不含模块，不是生产根）。未构建 UKI（BLS Type1 由 OpenABL 支持）。
- 产物位置：NixOS `~/build/artifacts/openabl/p3/` 与 Windows `D:\work\artifacts\openabl\p3\`（镜像哈希已双端核对一致）。

## 2. 尚未确认（UNKNOWN / BLOCKED）
| 项 | 评级 |
|---|---|
| 原厂 SDCC 图案在 J716F XBL 命中、SD 槽在 XBL 已启用/热插 | **UNKNOWN**（依赖 `sdcc:` 实测日志） |
| J716F XBL 实际选用的 dtbo overlay（Lenovo dtbo_1/3/5 候选） | **UNKNOWN** |
| USB VBUS 由 PMIC1 SCHG 还是 PM8150B SMB5+boost gpio2 驱动；UsbConfig/SCHG revision 与映射 | **UNKNOWN**（未经日志勿改 index） |
| OpenABL EFI/外部启动真机（签名层 P2 BLOCKED；QEMU 仅通用链） | **BLOCKED** |
| 原厂 ABL 通过 XBL QcomBds 可移动 `BOOTAA64.EFI` 路径启动外置 ESP | **UNKNOWN**（默认先启 LinuxLoader，见 P3_STOCK_ABL_EFI） |

## 3. 证据与位置
- OpenABL 源码：`Efi/Quirks.c`、`Core/BootDecision.c`、`Efi/Files.c`、`Efi/UsbHost.c`、`Core/UsbHostRegs.{h,c}`、`Core/Settings.c`、`Efi/MenuHost.c`、`Menu/Main.c`（行号见正文）。
- 原厂 DTB/DTBO：NixOS `~/tb_j716f_zui15/devicetree/{boot/dts/dtb_0.dts, dtbo/dts/dtbo_*.dts}`（sdhci :3692-3718；usb0 :15278-15322；Lenovo dtbo_1/3/5 sdhc_2 overlay 与 PM8150B/SMB5 节点）。
- 产物与命令：`~/build/artifacts/openabl/p3/README.md`、`logs/esp-listing.txt`、`workfiles/p3_mk_esp.sh`、`SHA256SUMS`；项目文档 `docs/project/DEVICE.md`、`HARDWARE-INVENTORY.md`、`docs/operations/POWER.md`、`docs/status/CURRENT.md`。

## 4. 风险 / 阻塞项
- USB 头号风险：SM8250 硬编码 SCHG PMIC index=1 绕过查询，而 J716F 板级 VBUS 证据在 PM8150B(SID2) SMB5+boost gpio2；写错 PMIC 可能无效或产生非预期电源动作——必须先日志取证，禁止盲改。
- SD 依赖运行时指令图案命中，若不命中则该路线需另行评估；无实机前不能断言 SD 可用。
- 外部 ESP 真机启动目前受 OpenABL 签名层 BLOCKED 制约（原厂 ABL 不支持外部 EFI）；本阶段仅完成离线镜像与 QEMU 通用链验证（见 `P3_LINUX_EFI_VALIDATION.md`）。

## 5. 下一阶段工作（需授权后才做）
1. 真机只读/受控外部启动实验（仅当签名问题解决或另有可用引导链）：
   - SD 优先：整卡写 `j716f-esp.img`，设 Boot source=SD（或 AltVolumeUp 按住 VolUp），串口日志 grep `sdcc:`（site/tries/bus speed/no ACMD41）、卷枚举、`j716f-probe` 条目、`devicetree from the entry`、`initrd:`/LoadFile2、探针标记；未命中则记录 XBL 指纹再评估，不盲改。
   - USB 次之：整盘写同镜像，设 Boot source=USB（或 AltVolumeUp），采 `USB host:`、`UsbConfig revision`、`host core/base`、`SCHG revision`、`EnableOtg(... PMIC 1)`、`OTG status`、`PORTSC`、`UsbIo`、`a USB filesystem after ... ms`；失败先记录 revision/状态再评审 SCHG index/板级 VBUS 方案。
2. 生产根准备：替换探针 initrd/options 为真实 initramfs 与 root cmdline（模块、固件、NixOS/Arch root 分区/UUID），另行设计分区/存储（注意原厂 GPT 无 ESP/独立分区）。
3. 保持不改共享脚本、不写设备状态（除获授权实验）。
