# P2 Linux EFI 启动存储方案 — TB-J716F

共同机制（已确认）：计划顺序 BootNext→OneShot→Default→BootOrder→逐盘条目→默认文件（`Boot/BootManager.c:507-566`）；BLS Type1 `\loader\entries\*.conf` 优先于 UKI `\EFI\Linux\*.efi`（`Boot/BootEntries.c:231-261`）；默认 `\EFI\BOOT\BOOTAA64.EFI`（含 BOOTARM/raw FAT 回退，`Efi/DefaultFiles.c:21-75`）；卷枚举 `Efi/Files.c:784-826` → BootSource 筛选（`Core/BootDecision.c:69-172`）。原厂前提：4096 扇区、无 ESP、无 vendor_boot、abl 在 LUN4、userdata 在 LUN0 占余量。

## 1. 已确认（方案对比）
| 方案 | 机制证据 | J716F 落位与要求 | Android 风险 | 复杂度 | 验证实验 |
|---|---|---|---|---|---|
| A USB 外置 | 选源 USB 需 BootSource=USB/AltVolumeUp（`Core/BootDecision.c:85-121`）；host 用 XBL 自带栈（SM8250 非 bundled，`Core/UsbHostRegs.c:27-28,89-92`；DWC3 回退基址 0xA600000 与原厂 ssusb@a600000 吻合） | FAT32 ESP（GPT/MBR 皆枚举）放 BOOTAA64/BLS/UKI；前提 VBUS 能拉起（见板级 USB 项，SCHG PMIC index 有疑点） | 零内部写入（仅 misc 尾 4KiB 设置）；拔盘即回滚 | 零代码 | 设 BootSource=USB 冷启，采集 usb:/SCHG/PORTSC 日志 |
| B userdata 镜像 | `Efi/NestedDisk.c:131-292` 探 userdata 首扇区 GPT（512/4096 双试）为只读 BlockIo；README:129-132 明示 initrd 须 `losetup -P`、4096 映像加 `--sector-size 4096` | `fastboot flash userdata` 覆写 userdata 开头，外层 GPT 不变 | **破坏性**：userdata fs 开头被覆 = 清数据、Android 首启大概率格式化；，仅靠 userdata 备份回滚 | 镜像+initrd 钩子（中） | 仅限已备份/可清机设备，验 NestedDisk 日志 |
| C 新建内部 ESP | `Core/Gpt.c:470-560` `GptInstallAfterUserdata` 把分区放 userdata 之后、回缩 userdata 尾界（双表、备份优先），卸载 `Core/Gpt.c:405-467`。**树内无安装器接线（仅定义+宣告两处命中）**，须外部工具（fastboot/Linux）改 GPT，属库逻辑非可达路径 | LUN0 只能从 userdata 尾部切（物理 displacement）；LUN4 放 ESP 不合理（A/B/验证链） | GPT LUN0 双表改写；userdata fs 尾截断→Android 可能 resize/format；LUN4/AVB 不动。卸载恢复边界但已占用块数据丢失 | 中高（自备改写+CRC验证+GPT备份） | 先离线副本往返验证；实机前置 gpt_main0/backup0 备份 + EDL 受控验证 |
| D SD 卡 | 选源 External（`Core/BootDecision.c:88-123`）；SDCC 通用补丁含 SM8250（356）（`Efi/Quirks.c:36,311-313,1323-1353`），运行时图案匹配是否命中 J716F 未知；原厂 sdhci@8804000 在 base DTB 为 disabled，dtbo 启用未知 | microSD FAT32 ESP，同 A 路径 | 零内部写入 | 零代码 | 插 SD ESP 冷启采 sdcc:/storage 日志 |

排除项：`boot_a` 放 UKI 无源码路径（OpenABL 无 Android boot/vendor_boot 解析，boot_a 非 FAT 卷），不列入路线。

## 2. 尚未确认
- 任一方案均未在 J716F 实机跑通；USB VBUS 驱动方、SD slot 在 XBL 启用状态、NestedDisk 在 J716F UFS 枚举行为均无日志证据。

## 3. 证据与位置
- 代码：上表 file:line；原厂 GPT：P1 固件报告（LUN0 userdata 余量、LUN4 abl/boot/dtbo、super 8GiB）。

## 4. 风险 / 阻塞项
- B 清数据；C 改 GPT + 树内无安装接线（复杂度高）；A 的 VBUS 单点、D 的 SDCC 图案命中未知。

## 5. 结论与下一阶段
**推荐：D（SD）优先、A（USB）次之**——零内部写入先行验证菜单/DTB/按键整链（SD 无 VBUS 不确定性，USB 基址吻合但 SCHG 路径有疑，见板级报告）；两者失败再考虑 B（限可清机），C 最后（前置 GPT 备份+EDL 受控验证）。本阶段未改 GPT。
