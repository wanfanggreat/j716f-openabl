# P1 上游审计 — OpenABL SM8250

审计基线：`j716f/tb-j716f-port` @ `32a26a206354d5f46b544519a5d85d576c636d7e`（fork `main` = `550129e`，与 upstream `main` 一致），`VERSION=1.3`。上游仓库 `OpenHandheldCollective/OpenABL`；本仓库 remote：`origin`（fork）、`upstream`（已配置）、`build`（NixOS bare，见构建环境报告）。

## 1. 已确认

### 构建流水线
- 入口 `./build.sh <chipset...|all> [--clean]`，需 git + Docker（`build.sh:7-12,67-68`）；`VERSION` 须为 `MAJOR.MINOR`（`build.sh:16-19`）。
- 基础镜像 `ghcr.io/tianocore/containers/fedora-40-dev:latest`，全程 `--platform linux/amd64`（`build.sh:21,77,100,164`）。派生镜像 tag 为其 Dockerfile + `pip-requirements.txt` 的 cksum；额外装 `glibc-devel.i686 python3-setuptools`、`fonttools==4.67.0`、edk2 pip 依赖、git `safe.directory '*'`（`build.sh:87-101`）。
- 容器挂载：repo→`/openabl`，`build/edk2`→`/workspaces/LinuxLoader`，`build/qtestsign`→`/qtestsign:ro`，`build/out`→`/out`（`build.sh:22-23,164-167`）。日志静默 10 分钟看门狗杀容器重试一次（`build.sh:140-175`）；完整日志 `build/abl-build.log`。
- 拉取固定源（`Scripts/fetch.sh:18-24`）：
  - edk2：`https://git.codelinaro.org/clo/la/abl/tianocore/edk2.git`，tag `KERNEL.PLATFORM.3.0.r23-02400-kernel.0`，commit `aef4e86045bd151a54d33bab8ae5e8e62462a8f4`
  - microui：`https://github.com/rxi/microui.git` @ `0850aba860959c3e75fb3e97120ca92957f9d057`
  - qtestsign：`https://github.com/msm8916-mainline/qtestsign.git` @ `f3df53a5f0e37ccee076541f30f9d5b8340fc2d3`
  浅拉取并校验 ref 解到固定 commit，否则中止（`Scripts/fetch.sh:38-45`）；edk2 树在 patch 或 `Abl/QcomModulePkg/` 哈希变化时重置重打补丁，保留构建产物（`Scripts/fetch.sh:55-71`）。
- `Scripts/abl.sh`：按 chipset 保存/恢复构建树（生成 makefile 含绝对路径，`Scripts/abl.sh:10-25`）；菜单 EFI 拷入 `QcomModulePkg/Prebuilt/OpenAblMenu/`，写入镜像 tag `OABLIMG1`+芯片名+版本（`Scripts/abl.sh:32-36`）；`qtestsign.py "$sign" -o /out/abl_signed-<SOC>.elf abl unsigned_abl.elf` 签名并生成 `.sha256`（`Scripts/abl.sh:47-50`）。
- 产物：`build/out/abl_signed-<CHIPSET>.elf` + `.sha256`，及 `openabl-recovery-flashable-<chipset>.zip`（`build.sh:180-193`；`README.md:148-152`）。
- 菜单程序：clang + lld-link，`/entry:efi_main`，子系统 `efi_boot_service_driver` 常驻（协议 + ExitBootServices 回调需要），`-Oz` freestanding aarch64（`Makefile:69-94`）。
- CI：`.github/workflows/build.yml` 在 `v*` tag / 手动触发时 `ubuntu-latest` 上 `./build.sh all`，按 pin 哈希缓存拉取源到 `sources` 预发布（`build.yml:7-52,34-49`）。

### SM8250 确切参数（`build.sh:36-52`）
默认值（`build.sh:37`）：`SIGN=-v7 PVMFW=true KERNEL_PROTOCOL=1 BUNDLED_USB=0 ABL_EXTRA="" OWN=""`。
SM8250 仅覆盖 `SIGN=-v6 PVMFW=false`（`build.sh:49`）。推导结果：
- 签名 `qtestsign -v6`（`Scripts/abl.sh:48`）
- `PVMFW_ENABLED=false`（`build.sh:122`）
- `KERNEL_PROTOCOL` 保持 `1` → `DISABLE_KERNEL_PROTOCOL=0`（`build.sh:122` 计算 `1-KERNEL_PROTOCOL`）。仅 SDM845 设 `KERNEL_PROTOCOL=0`（`build.sh:40`，注释 `build.sh:32-35`：SDM845 的 XBL 无 kernel protocol）
- `BUNDLED_USB=0` → 不带 `ABL_USB_HOST_BUNDLED_STACK=1`（仅 SM6115，`build.sh:42,123`）
- `ABL_EXTRA=""`（仅 SM6115 设 `TARGET_SOC_SM6115=1`）
- `OWN=""` → 菜单 `FEATURES=''`，即 SM8250 菜单不含 `park-display` / `sdcc-*` / `loader-quirks` 任一特性（对比：`park-display`=q7790/sm8650/sm8750，`sdcc-*`=sm4450/sm6450/sm7675，`loader-quirks`=sdm845/sm6115，`build.sh:39-48`；特性定义为 `-DOABL_<FEATURE>`，`Makefile:48-57`。注意 `Makefile:45` 的独立默认值含 sdcc+loader-quirks，但 `build.sh` 按芯片覆盖）

传给高通 ABL 的公共参数（`build.sh:104-111`）：`VERIFIED_BOOT_ENABLED=1 AB_RETRYCOUNT_DISABLE=0 QSPA_BOOTCONFIG_ENABLE=0 ABL_USB_HOST=1 OPENABL_MENU=1 BOARD_BOOTLOADER_PRODUCT_NAME=OpenABL BOARD_BOOTLOADER_PRODUCT_VERSION=$VERSION CLANG_PREFIX=aarch64-linux-gnu- TARGET_ARCHITECTURE=arm64 REMOVE_CARVEOUT_REGION=0` 及主机工具链 clang/lld。补丁侧接线：`Abl/openabl.patch:1941-1944,1972-1974,2143-2146`。

### ABL 替换与 Android 原生路径
- 补丁 35 文件 2149 行（`Abl/openabl.patch`）。`OPENABL_MENU=1` 时把菜单 PE32 嵌入 FVMAIN（GUID `3f1d0c7a-…`，UI 名 `OpenAblMenu`），镜像 tag FREEFORM 放在压缩 FV 外（`Abl/openabl.patch:2053-2082`）。**FD 强制 512 KiB，注释称 “512 KiB on every chip; abl_a/abl_b are 1 MiB on every device”**（`Abl/openabl.patch:2031-2037`；`Makefile:26-27` 同述）——此为上游硬假设，TB-J716F 必须以原厂 GPT 核实（见兼容性差距报告）。
- 入口：`LinuxLoaderEntry` 近顶部调 `OpenAblMenuEarly()`（`Abl/openabl.patch:458-459`），后段调 `OpenAblMenuMain(...)`，非 `EFI_UNSUPPORTED` 即跳过原厂 fastboot/Android 流程（`Abl/openabl.patch:468-485`）。Early 阶段装 `OPENABL_ABL_LIB_PROTOCOL`（ABL 的 decompress+libfdt）并以 `FLAG_EARLY` 启动菜单；Main 阶段ABL 复用已加载的常驻菜单拷贝（`Abl/QcomModulePkg/Library/BootLib/OpenAblMenu.c:39-41,287-428`；菜单侧 `Menu/Main.c:983-1096`）。
- Android 路径保持高通原生：菜单请求 `BOOT_ANDROID[_RECOVERY]` → ABL 设 `BootIntoRecovery`、清 FdtRw 缓存、调原厂 `LoadImageAndAuth` + `BootLinux`（`OpenAblMenu.c:120-139,231-234`）。即 boot image、AVB、槽位选择（`MultiSlotBoot`）仍是原厂 ABL 机制，无自定义 Android 加载器（`README.md:134-137`）。补丁对原厂行为的真实改动：菜单注入的 `androidboot.*` 追加（`Abl/openabl.patch:910-925`）、抑制 vendor_bootconfig 重复 `androidboot.boot_devices`（`897-905`）、**禁用原厂 `GetMemoryLimit()`**（`832-833` 直接 return `EFI_UNSUPPORTED`）——移植时需关注。
- Verified boot：VB 状态 cmdline 自 revision `>0x10002` 追加，注释明言 “as the stock SDM845 and SM8250 ABLs do”，缺失则 Android 视为 locked（`Abl/openabl.patch:1802-1805`）；移除 VB 警告界面（`1813-1826`）。
- Recovery：菜单 `ACTION_BOOT_ANDROID_RECOVERY` + misc BCB / `fastboot reboot recovery` 经 `BootIntoRecovery` 透传；charger 屏补丁强制开启（`Abl/openabl.patch:636-637`），SM6115 专属 PON charger 逻辑不适用 SM8250（`777-824`）。
- Fastboot：原厂 `FastbootInitialize` 拆为可调用的 Start/Poll/Stop/Gadget/TextMenuLoop（`Abl/openabl.patch:1645-1792`），`oem log` 命令、`version-bootloader` 发布为 `PRODUCT_VERSION`（`1369-1525`）；菜单 UI 失败回退高通文本菜单（`Menu/Main.c:603-610`）。EDL 入口为菜单薄封装 `RebootDevice(EMERGENCY_DLOAD)`（`OpenAblMenu.c:178-197`）。

### Linux 启动链
- 计划顺序（`Boot/BootManager.h:9-15`；`Boot/BootManager.c:507-566`）：BootNext → `LoaderEntryOneShot` → `LoaderEntryDefault` → BootOrder 的 `Boot####` → 逐盘条目（BLS Type #1 `\loader\entries\*.conf` 优先、再 UKI `\EFI\Linux\*.efi`，`Boot/BootEntries.c:231-261`；常量 `Core/Bls.h:25-30`）→ 默认文件 `\EFI\BOOT\BOOTAA64.EFI`（另含 `BOOTARM.EFI` 回退与 raw FAT32 回退，`Efi/DefaultFiles.c:21-138`）。`README.md:73-84` 的三步摘要未提 OneShot/Default 与 BOOTARM，代码为准。
- `loader.conf` timeout：首个含 timeout 的允许盘胜出，`LoaderConfigTimeout` 覆盖，`LoaderConfigTimeoutOneShot` 一次性强制显示（`Menu/Main.c:659-758`；`Core/Bls.h:150-165`）。
- 内核/initrd/DTB：内核经 EFI stub 启动（gzip 先解压，非 PE/zstd/LZ4 拒绝，`Boot/LinuxBoot.c:31-261`）；initrd 多文件拼接补齐至 4 字节经 `LINUX_EFI_INITRD_MEDIA_GUID` LoadFile2 供给（`Boot/LinuxBoot.c:357-455`）；DTB 优先级：条目自带 `devicetree` → 菜单选中的 device model → 固件默认不替换（`Boot/Booter.c:199-222,518-523`）。Model DTB 来源：`\boot\grub`、`\dtbs`、`\dtbs\qcom`、`\dtb`、`\dtb\qcom` 的 `.dtb` 及 UKI 的 `.dtb/.dtbauto` 段（`Efi/Models.c:22-36`），按 root `compatible` 匹配 SoC（`Efi/Models.c:106-114`；`Core/Soc.c:15-30`）。BLS 条目 overlays 尚未应用（仅日志忽略，`Boot/Booter.c:436-447`）。`EFI_DT_FIXUP_PROTOCOL` 供给 systemd-boot/GRUB≥2.12（`Efi/Handover.c:674-675`；`Efi/DtFixup.c:19-119`）。
- Splash：DTB `splash_region`/`cont_splash_region` 的 `<0 addr 0 size>` 才回写 XBL framebuffer（`Efi/Splash.c:60-190`）；无此节点则 Linux 启动前关屏。

### 内存 / ExitBootServices / 运行时服务
- `HandoverPrepare`（`Efi/Handover.c:668-730`）：carveout 保留 → 固件表 → model DTB → 回收 DRAM（carveout 间隙）→ 释放死 XBL 区（双命名代，缺名跳过，`928-1096`）→ 显示区减 framebuffer 释放。XBL 区名从 UEFI Config Lib 运行时发现，非硬编码（`Efi/Handover.c:36-193`）。
- SM8250 carveout 表 `Core/Carveouts.c:88-108`（chip id 356），`splash_region@9c000000` 故意排除（`107`）。
- 运行时服务缺口表仅 SDM845/SDA845/SM6115/QCS6125（`Efi/Handover.c:475-489`）：**SM8250（356）不在表内** → 无 `EFI_RT_PROPERTIES_TABLE`、不拒绝 `SetVirtualAddressMap`。ESRT 全芯片安装（`500-602`）。UEFI 变量需内核 QSEECOM 白名单，树内补丁已加 `qcom,sm8250`（`Linux/0001-…patch:6-30`）。
- SM8250 专属运行时 quirks（按 ChipId，非 FEATURES）：PartitionDxe GPT-clobber 抑制、FAT-cache group-mask 上限（`Efi/Quirks.h:49-64`；`Efi/Quirks.c:1544,1629-1723`）。
- `park-display` / `loader-quirks` / `sdcc-*` 均不适用 SM8250（见上表映射）。但通用 SDCC UHS 补丁全芯片运行，XPC 亦含 SM8250 id 356（`Efi/Quirks.c:23-36,311-326`）。

### A/B、misc、固件自更新
- 槽位状态读 GPT 属性位 48-55，仅看 `boot_a/boot_b`（`Core/AbSlot.h:9-55`；`Core/AbSlot.c:55-113`）；Android 自身槽位选择仍原厂。两槽都须刷 ABL（`README.md:23-32`）。
- 设置存 `misc` 末 4 KiB，magic `OABLVARS` + CRC32（`Core/SettingsStore.h:7-67`）；假设 Android 用前 64 KiB 且 misc ≥1 MiB 尾部空闲（`9-11`）——需 TB-J716F GPT 核实。
- 自更新（`Core/FwUpdate.c:125-223`）：查 `\openabl\update\*.elf` + `.sha256`（Linux/Android 启动时查，recovery/charger 不查）；校验 SHA256、大小 ≤ 较小 abl 分区（另有 1 MiB 读上限 `Efi/FwUpdate.c:24-287`）、ELF/MBN 段摘要、镜像 tag、与在装 ABL 的 ELF 类型/MBN 版本/软件 ID/签名种类一致（`Core/AblImage.c:308-333`；MBN v6 时 sw-id 双方为 0，检查为空转）。先写非活动槽、读回重试 3 次、失败恢复旧镜像（`Efi/FwUpdate.c:130-217`）。已装 ABL 无 tag 则拒绝 → 首次安装必须 fastboot（`README.md:245-246`）。
- Recovery zip：`update-binary` 比对 ELF+MBN 版本（`RecoveryFlashable/…/update-binary:95-108`），`dd` 写 abl_a/abl_b，装 `product/etc/openabl.img` + addon.d（`145-161`；注意其内无分区大小守卫，仅靠 MBN 门 + 512 KiB FV 假设）。

### 签名版本（树内证据边界）
- `qtestsign.py` 为外部固定拉取（`Scripts/fetch.sh:23-24`；`LICENSES.md:53` “signs the image; not in it”），`-v5/-v6/-v7` 语义在本树无定义（grep 仅 `build.sh` 传参）。本树可证的是菜单解析的 MBN 布局：v6=SHA-384、表在 `48+qcom_meta+oem_meta`；v7 表在 `40+meta+qcom_sig+qcom_chain`（`Core/AblImage.h:9-16`；`Core/AblImage.c:119-306`；测试含 v6/v7 合成镜像 `Tests/FwUpdate.c:240,268`）。
- 结论性约束：SM8250 的 `-v6` 镜像自更新/recovery 安装要求在装 ABL 亦为 MBN v6；TB-J716F 原厂 ABL 的 MBN 版本与 XBL 是否接受 qtestsign `-v6` 测试签名，树内不可判定，须原厂固件审计 + 设备证据。

## 2. 尚未确认
- 拉取后的 edk2 树中高通 `make_abl.sh` 默认值（公共参数之外）未在本机复核（`build/` 审计时不存在；NixOS 构建中）。
- qtestsign `-vN` 算法/密钥/接受性——外部工具，本树无定义。
- TB-J716F 板级适配点零证据（见下）。

## 3. 证据与位置
见正文逐项 `file:line`。关键入口：`build.sh:36-52,104-130`、`Scripts/fetch.sh:18-71`、`Scripts/abl.sh:32-50`、`Abl/openabl.patch:2031-2082,458-485,832-925,1802-1826`、`Abl/QcomModulePkg/Library/BootLib/OpenAblMenu.c:80-428`、`Boot/BootManager.c:507-566`、`Boot/LinuxBoot.c:156-455`、`Efi/Handover.c:475-730`、`Core/FwUpdate.c:125-223`、`Core/AblImage.c:119-333`。

## 4. 风险 / 阻塞项
- **分区几何硬假设**：512 KiB FV、abl 1 MiB、misc ≥1 MiB 尾 4 KiB 空闲——与 TB-J716F 原厂 GPT 不符则镜像装不下或设置损坏。
- **MBN 版本门**：原厂 ABL 非 v6 时 `-v6` 构建无法自更新/recovery 覆盖（fastboot 首装仍需 XBL 接受测试签名）。
- **板级默认猜测**：显示旋转自动值对竖装面板猜 270°（`Core/DeviceTree.c:148-183`；`Core/Panel.c:107-160`），J716F 面板可能相反（有手动 0/90/180/270 设置）；PanelLines 表仅 Pocket Max/Air Y Pro/RP5，无 Lenovo（`Core/Panel.c:252-312`）。
- USB host（SM8250 配方 `Core/UsbHostRegs.h:28-100`；VBUS 经 PMIC1 SCHG、DWC3 回退 `0xA600000`，USB-config revision ≥`0x10005` 偏移）与 J716F PMIC/XBL revision 是否匹配未知。
- 按键映射假设高通 keypad 扫描码（`Efi/Input.c:28-70`；`Core/BootDecision.c:14-59`），J716F PWR/VOL 经 XBL 上报未经证。
- DTB model 匹配要求 root compatible 含 `qcom,sm8250`（`Efi/Models.c:106-114`）；J716F 精确 model 串须来自其 DTB；BLS overlays 未应用。

## 5. 下一阶段工作
- 以原厂 GPT/ABL 元数据逐项核对几何与 MBN 版本（P1 原厂固件报告）。
- NixOS 原样构建基线与哈希见构建环境报告。
- P2 前置实验设计：test-boot（先内存启动后落盘）需先有可恢复路径；面板旋转/按键/USB PMIC 须设备证据，不移植他机参数。
