# P3 原厂 ABL 的 EFI 启动能力分析 — TB-J716F

只读离线静态分析（NixOS 仓库外 `~/p3-work/`），未改仓库、未写设备、未进 EDL、未刷机。核心结论：**原厂 `abl.elf` 本身不支持加载外部 EFI 应用；完整链（XBL QcomBds 残留可移动 EFI 代码）是否可达为 UNKNOWN，不能当可用路线。**

## 1. 已确认

### 镜像结构（关键前置发现）
- `abl.elf`（151,552 B，SHA256 `694e55a6…04e1d`）：ELF32/ARM 只是 MBN v6 外壳；LOAD 段（off `0x3000`，len `0x22000`=139,264 B）是外层 FFS FV（`FvLength=0x22000`，唯一 FFS 文件类型 0x0B FIRMWARE_VOLUME_IMAGE），其 LZMA guided section（GUID `ee4e5898-3914-4259-9d6e-dc7bd79403cf`）解压得 430,280 B 内层 FV（`FvLength=0x690c0`），内仅 1 个 FFS APPLICATION：GUID `f536d559-459f-48fa-8bbc-43b554ecae8d`、UI `LinuxLoader`、`EFI_SECTION_PE32` 430,080 B → `LinuxLoader.efi`。
  - `LinuxLoader.efi`：**PE32+ AArch64（machine 0xAA64）、subsystem EFI Application**；Debug 路径 `.../QcomModulePkg/Application/LinuxLoader/LinuxLoader/.../LinuxLoader.dll`。
  - 既有分析树 `~/tb_j716f_zui15/native/archive/image/abl.elf/` 无效（Ghidra 把 FV 头当入口，仅 1 个 `halt_baddata` 假函数/0 字符串）；能力判断必须基于解包后的 `LinuxLoader.efi`。

### ABL = EDK2/UEFI 应用，但不是完整固件/BDS
- 字符串含 EDK2 源码路径（`MdePkg/Library/UefiBootServicesTableLib`、`UefiRuntimeServicesTableLib`、`UefiDevicePathLib`、`UefiMemoryAllocationLib`、`DxeHobLib`、`QcomModulePkg/Library/BootLib/Board.c`、`QcomModulePkg/Library/avb/libavb/*` 等），断言 `gST/gBS/gRT != 0`，导入表用 `LocateProtocol`、`CreateEventEx`、`GetMemoryMap`、`ExitBootServices`、Runtime `GetVariable/SetVariable/ResetSystem`。→ **CONFIRMED：LinuxLoader 是 QcomModulePkg EDK2 UEFI 应用**。
- 内层 FV 只有该应用：**无** DxeCore/BdsDxe/驱动/FAT/文件系统/Shell/Boot Manager。EDK2 核心与驱动位于 **XBL FV**（xbl.elf 顶层 FV `0x81d90` `FvLength=0x265000` + gzip 嵌套 FV 解压 6,135,816 B，共 114 模块：DxeCore、QcomBds、SecurityStubDxe、VerifiedBootDxe、VariableDxe、Fat、PartitionDxe、SdccDxe、UFSDxe、XhciDxe/UsbBusDxe/UsbMassStorageDxe/UsbKbdDxe、DisplayDxe、ButtonsDxe 等）。
- LinuxLoader 内无 BDS、无 Shell、无 Boot Manager；不访问 gBS `LoadImage`(0xc8)/`StartImage`(0xd0)（仅有标准协议 GUID：SimpleFileSystem、BlockIo、DevicePath、GraphicsOutput；`LoadImageAndAuth`/`LoadImageFromPartition` 是 Qualcomm AVB/分区读取内部函数名）。
- 其菜单是 Qualcomm Android 菜单（verified/boot/fastboot/recovery），fastboot 命令表有 `download`/`flash`/`erase`/`getvar`/`oem-*`/`continue`/`reboot-*`/`snapshot-update`，**无 `boot`/`boot:` 命令**（unknown command 走 :2309）。

### XBL/QcomBds 中的 UEFI/BDS 证据（静态存在、可达性 UNKNOWN）
- XBL 顶层 FV 的 `uefiplat.cfg` 实际文本：`DefaultBDSBootApp = "LinuxLoader"`、`DefaultChargerApp = "QcomChargerApp"`、`EnableShell = 0x1`、`SecurityFlag = 0xC4`、`EnableMultiThreading = 1`；内存映射行 `0xA0000000, 0x10000000, "Kernel", ...`。
- `QcomBds`（XBL 内）：`LaunchAppFromGuidedFv fcn.0x20fcc` 调 `gBS->LoadImage`(0x211bc, BootPolicy=1)/`StartImage`(0x212c8)；`fcn.0x203a4` 读 `DefaultBDSBootApp`（"LinuxLoader"），`fcn.0x11cb8` 先调默认应用后读变量 `AttemptUSBFirst`，非零才走可移动路径 `fcn.0x11f88`；`fcn.0x1d438`/`fcn.0x1f134` 引用 `\EFI\BOOT\BOOTAA64.EFI` 与 `Could not find bootable handle`；字符串含 `BootOrder`/`BootNext`/`BootCurrent`/`Boot%04X`/`Efi System Partition`/`AttemptUSBFirst`/`Authentication failed`。
- 但：**无 Shell 模块**（两 FV 共 115 FFS 枚举无 Shell；`EnableShell` 键未被提取模块代码引用；`BDS_Menu.cfg` 引用的 Shell/SecurityToggleApp/DebugPolicyToggleApp/UsbfnMsdApp 均不存在）；`QcomBds` 不引用 `BDS_Menu`；默认流程先启 `LinuxLoader`，其正常启动内核后 `ExitBootServices` 不返回 BDS。
- 安全策略：`QcomBds fcn.0x20018` 读 `SetupMode` 写 `SecureBoot`（SetupMode==1→0 否则 1）、`SignatureSupport`；有 `SecurityStubDxe`/`SecRSADxe`/`ASN1X509Dxe`/`HashDxe`；`SecurityFlag=0xC4` 按注释位定义 = 0x4(CommonMbnLoad)+0x40(LoadSecApp)+0x80(LoadKeymaster)，**bit0 SecBootEnableFlag(0x1) 未置位**（该文本是否实际生效/默认 PK 与策略 = UNKNOWN；不能据此断言无安全启动，设备历史属性仍报 secureboot=1）。Android 侧 AVB 为 libavb `LoadImageAndAuthVB2`/`ValidateVbmetaPublicKey`（`Use lenovo public key`），与外部 EFI 应用验签不是同一机制。

### 三层概念严格区分
| 层次 | 结论 |
|---|---|
| ABL 内部使用 EDK2 | **CONFIRMED**（LinuxLoader 是 EDK2 UEFI 应用，链接 EDK2 库） |
| ABL 实现/暴露 UEFI 协议 | 使用标准 Boot/Runtime Services 与 SimpleFS/BlockIo/GOP；**未实现** BDS/Boot Manager/Shell/外部 EFI 加载 |
| ABL 实际支持加载外部 Linux EFI 应用 | **abl.elf：CONFIRMED 不支持（无 LoadImage/StartImage/Shell/外部路径）**；完整 XBL+ABL 链的可移动 `BOOTAA64.EFI` 路径存在代码但默认不触发且需 `AttemptUSBFirst` 等条件，**UNKNOWN 不可当路线** |

## 2. 尚未确认（UNKNOWN / BLOCKED）
- XBL QcomBds 可移动 EFI 路径能否在无 Shell/菜单下被置位并执行、是否被 Authentication/Security 拒绝——UNKNOWN（无实机实验授权）。
- UEFI SetupMode/PK 运行时值与 `SecurityFlag=0xC4` 实际语义——UNKNOWN。
- `fastboot boot`：设备既往实测返回 `remote: 'unknown command'`，命令表亦无 boot——**BLOCKED/不存在**（二级实机证据 + 静态命令表互证）。
- 设备当前连接状态（本轮无实机，历史值为 `kernel:uefi`、`current-slot:a` 等）。

## 3. 证据与位置
- NixOS `~/p3-work/abl_fv/`（`LinuxLoader.efi` 提取与 strings/ra2/r2 反汇编）、`~/p3-work/xbl_inner.fv`、`~/p3-work/xbl_mods/`（114 模块、`uefiplat.cfg.txt`、`QcomBds` 反汇编、`BDS_Menu.cfg`）；原件只读引用 `~/build/env/openabl/p2-work/stock/…/{abl,xbl,xbl_config}.elf`（哈希同 P1/P2）。
- 既有 U-Boot 项目文档（只读参考）：`~/build/src/j716f-u-boot/doc/board/qualcomm/j716f.rst`（`fastboot boot` unknown command、EDK2 linuxloader、无 vendor_boot、kernel-entry pass-through）。

## 4. 风险 / 阻塞项
1. 不要把 XBL `QcomBds` 残留的可移动 EFI 代码误判为“原厂支持外置 EFI 启动”：默认 app 为 LinuxLoader、无 Shell/菜单接线、可能被认证拒绝、无设备证据。
2. 原厂 ABL 无外部 EFI 加载入口；OpenABL 虽提供 EFI 路径但 P2 已判签名 BLOCKED。故“保留原厂 ABL + 外置 EFI 应用”**不是当前可依赖的路线**（唯一残存 XBL 条件路径属 UNKNOWN，需专门受控实验才能升级评级）。
3. LinuxLoader 反编译空壳树不可再引用；后续以 `~/p3-work` 提取的 `LinuxLoader.efi`/XBL 模块为准。

## 5. 下一阶段工作
- 如需收窄“XBL 可移动 EFI 路径”UNKNOWN：只在获得授权后设计受控实验（验证 `AttemptUSBFirst` 默认值/可写性、FAT32 SD/USB 枚举、`Authentication failed` 触发条件）；本轮禁做。
- 主路线评估见 `P3_ANDROID_BOOTIMAGE_LINUX.md` 与 `P3_SUMMARY.md`。
