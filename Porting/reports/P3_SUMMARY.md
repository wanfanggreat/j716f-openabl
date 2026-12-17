# P3 综合决策 — TB-J716F 启动路线比较与 P4 建议

依据：`P3_STOCK_ABL_EFI.md`、`P3_ANDROID_BOOTIMAGE_LINUX.md`、`P3_SECURE_BOOT_DECISION.md`、`P3_LINUX_EFI_VALIDATION.md`、`P3_EXTERNAL_BOOT.md`、`P3_EDL_PROBE_PLAN.md` 及 P1/P2 报告。全程只读/离线：未刷 ABL、未写 boot/dtbo/vbmeta/GPT/misc、未解锁、未进 EDL、未跑 Sahara/Firehose、未 `fastboot boot`。

## 1. 已确认（CONFIRMED / LIKELY）

### 三条路线判定
| 维度 | A. 原厂 ABL + EFI 应用 | B. 原厂 ABL + Android Boot Image v2 Linux | C. OEM 签名 + OpenABL |
|---|---|---|---|
| 是否需 OEM 私钥 | 否 | 否（需解锁态允许 AVB 校验错误） | **是（无公开合法渠道 → BLOCKED）** |
| 是否替换 ABL | 否 | 否 | 是（abl_a/b） |
| 是否改 GPT | 否 | 否 | 否（基础；外部 ESP 走 SD/USB） |
| Android 原生启动 | 完全保留 | ABL/fastboot/recovery 保留；**boot_a 被 Linux 镜像占用**（恢复原 boot.img 才回 Android；当前无空闲分区/boot_b 需切槽） | 设计保留，但 ABL 替换有变砖风险 |
| 支持 NixOS | 若 EFI 可加载则支持 | 支持（Linux 内核/initrd/root 流程） | 支持（原生 EFI/BLS/UKI） |
| 能否使用 SD 卡 | 理论（若 XBL 路径可用） | **SD 可作根/数据，不可作启动镜像位置**（stock ABL 只读 boot_a/b/recovery） | 可作外置 ESP 首启（SD 优先） |
| 可靠恢复路径 | 好（不动启动分区） | 中（EDL 握手未实测；需先备份 boot_a/回滚） | 中低（换 ABL 双槽，EDL 未实测） |
| 实现复杂度 | 低（若可用） | 中（打包/AVB NONE footer/DTB-dtbo/initrd）+ 真机写入 | 高（且被签名阻塞） |
| 实机验证条件 | 无法：原厂 `abl.elf` 无外部 EFI 加载入口（**CONFIRMED**）；仅 XBL QcomBds 残留可移动路径 **UNKNOWN** | 需解锁态确认、boot_a 备份/回滚、EDL 受控验证、受控写入授权 | 需 Lenovo OEM 授权/工程模式（无证据） |
| 评级 | **CONFIRMED 不支持（ABL 层）/ UNKNOWN（XBL 条件路径）→ 不可依赖** | **技术可行（自定义 v2 boot image 经 ABL 已由 U-Boot 实机 CONFIRMED；直接 mainline image LIKELY 未实测）；`fastboot boot` BLOCKED 不存在，只能写 boot_a** | **BLOCKED（签名+无合法授权+无工程模式证据）** |

### 关键证据摘要
- **原厂 ABL**：`abl.elf` 解包后仅一个 `LinuxLoader.efi`（PE32+ AArch64、EDK2 应用），无 BDS/Shell/FAT/LoadImage/StartImage/外部 EFI 路径；fastboot 命令表无 `boot`；原厂 ABL 命令表亦无 `flashing unlock`/`oem unlock`。XBL 含 DxeCore/QcomBds/FAT/SDCC/UFS/USB 驱动与 `\EFI\BOOT\BOOTAA64.EFI` 可移动路径代码，但 `DefaultBDSBootApp=LinuxLoader`、无 Shell 模块/菜单接线，可达性 UNKNOWN；`Authentication failed`/SecurityStubDxe 等策略实际生效未知。
- **Android boot image**：原厂 ABL 支持 v2、gzip 内核、DTB/DTBO overlay、AVB、`/chosen` initrd/bootargs；stock `boot.img` 为 v2、raw ARM64 Image（flags 0xa）、gzip ramdisk、4 FDT、AVB footer（Algorithm NONE）；`vbmeta.img` Flags 0、hash 覆盖 boot/dtbo/recovery；历史设备 `unlocked:yes`、`verifiedbootstate=orange`、`flash.locked=0`（当前连接状态 BLOCKED，未实读）。U-Boot 项目 2026-12-02/03 已实机验证自定义 v2 boot image 经原厂 ABL 启动（解锁态）；直接 mainline Linux `Image` 经 ABL 为 LIKELY；`fastboot boot` 实测 `unknown command`，无空闲分区/recovery 非空闲，故无零写入测试。
- **Secure Boot/OEM**：历史 getprop `ro.boot.fused=true`/`efuse=1`/`secboot=1`/`secureboot=1`、getvar `secure:yes`、`kernel:uefi`、`current-slot:a`、`slot-count:2`；原厂链 Lenovo Root/Attestation（rsassaPss）vs OpenABL qtestsign 全 0xFF 假签名+NOT SECURE 链；无公开 Lenovo OEM 签名渠道/工程模式证据；Android 解锁状态 ≠ XBL 接受未签名 ABL。**路线 C 判 BLOCKED，停止假签名 ABL 方向。**
- **Mainline Linux EFI**：本地快照内核 `583350f6`（7.3.1）、工程仓 `a1e8cc16`（GitHub `dev` 漂移 `ec0b445`）；生产配置 `EFI=y`/`EFI_STUB=y`/`EFI_GENERIC_STUB=y`/`EFI_ARMSTUB_DTB_LOADER=y`/`EFI_ZBOOT=n`/`BLK_DEV_INITRD=y`/`CMDLINE=""`/4K pages；生产 `Image` 29,280,768 B（`cf826750…d5e375`）本身是 PE32+ EFI stub，可作 `BOOTAA64.EFI`；DTB `082e7baa…` compatible `lenovo,j716f`,`qcom,sm8250`。QEMU 11.1.2+AAVMF（`virt,acpi=off`）离线验证成功：GPT/FAT32 ESP → BOOTAA64.EFI → EFI stub → 内核 → 外部 initrd → `/init` 执行（测试内核 `b7a00525…`）；生产 Image 直启也成功到 VFS panic（无 initrd/root=，预期）。QEMU 只证通用链，不代表真机板级。
- **可复现 ESP**：`j716f-esp.img` 128 MiB，SHA256 `c9e30471…4dfd`（SD/USB 共用；含 BOOTAA64.EFI、`\linux\Image`、探针 initrd、DTB、BLS `j716f-probe.conf`、README）；已同步 NixOS `~/build/artifacts/openabl/p3/` 与 Windows `D:\work\artifacts\openabl\p3\` 并双端哈希核对。
- **外置 SD/USB**：OpenABL 代码支持 SD(External)/USB 卷筛选与 AltVolumeUp 语义；原厂 Lenovo dtbo 变体 enable `sdhc_2`（`qcom,sdhci-msm-v5`，cd-gpios TLMM 0x4d、pwr-gpios 0x74），microSD 槽存在；但 SM8250 SDCC 补丁依赖运行时 XBL 指令图案，命中与否 UNKNOWN。USB DWC3 基址 `0xa600000` 吻合，但 VBUS 证据指向 PM8150B(SID2) SMB5+boost gpio2，而 OpenABL SM8250 硬编码 SCHG PMIC index=1（绕过查询）——头号未证点，未改 index。
- **EDL**：仅完成准备计划（`P3_EDL_PROBE_PLAN.md`）；`-DryRun -ProbeDevice` 仍会执行 Sahara 上传（握手动作）并读 6 LUN GPT；本轮未运行、未进 EDL。恢复可信度仍为“文件完整 CONFIRMED、握手/全量恢复未验证”。

## 2. 尚未确认（关键 UNKNOWN / BLOCKED）
- 当前实机连接/实时 props（本轮无设备，仅历史日志；历史 `unlocked:yes`/orange 为依据但非本轮实测）。
- XBL 对 ABL 的实际认证策略（无符号/源码；工程模式/测试签名接受性无证据 → 路线 C BLOCKED）。
- 直接 mainline `Image` 经原厂 ABL：`dtbo_a` overlay 对 mainline DTB 的影响、DTB 标签匹配、`KernelBaseAddr/KernelSize` UEFI 变量实值、initrd/cmdline/显示/按键——LIKELY 未实机验证。
- XBL QcomBds 可移动 EFI 路径可达性（`AttemptUSBFirst`、Authentication）——UNKNOWN，不可依赖。
- SDCC 图案命中与 USB VBUS/PMIC 映射——UNKNOWN；QEMU 未验证 OpenABL BLS/LoadFile2/DTB handoff。
- EDL 握手与 programmer 接受性——未授权验证。
- 内核/工程仓 GitHub `dev` 漂移：产物绑定本地 `a1e8cc16`/`583350f6`；后续更新需重打包 ESP。

## 3. 证据与位置
七份 P3 报告（`Porting/reports/`）：`P3_STOCK_ABL_EFI.md`、`P3_ANDROID_BOOTIMAGE_LINUX.md`、`P3_SECURE_BOOT_DECISION.md`、`P3_LINUX_EFI_VALIDATION.md`、`P3_EXTERNAL_BOOT.md`、`P3_EDL_PROBE_PLAN.md`、本文件。产物：NixOS `~/build/artifacts/openabl/p3/`、Windows `D:\work\artifacts\openabl\p3\`（`j716f-esp.img` 双端哈希一致）。临时/分析：NixOS `~/p3-work/`、`~/build/work/p3/`（仓库外）。历史日志：`D:\TB-J716F_los24\logs\getvar-all-2026-10-14b.txt`、`logs/p3-e22-20261105/zui15-stock-20261105/getprop.txt`（主代理已复核关键行）。U-Boot 项目文档只读引用 `~/build/src/j716f-u-boot/doc/board/qualcomm/j716f.rst` 等。报告无专有二进制（仅哈希/偏移/字符串）。

## 4. 风险 / 阻塞项
1. **路线 C 签名硬阻塞**：无 OEM 私钥/合法授权/工程模式证据，禁止假签名 ABL 继续开发或刷写。
2. **路线 B 的写入风险**：无 `fastboot boot`，测试必须写 `boot_a`（破坏性）；当前无已验证 EDL 握手回滚，前须备份 boot_a、确认解锁态、获明确写入授权。
3. **板级未证点**：直接 mainline image 的 dtbo overlay/DTB 选择/Kernel window 变量；SDCC 图案；USB VBUS/SCHG PMIC。
4. **路线 A 不能当作可用路线**：原厂 ABL 不支持加载外部 EFI 应用；XBL 条件路径未证。
5. 设备当前未连接，实时状态（slot/unlocked/verifiedbootstate/当前内核/分区）BLOCKED。

## 5. 推荐路线与 P4 需要哪些授权/测试
**推荐路线：B（原厂 ABL + Android Boot Image v2 Linux）作为唯一当前未被签名阻塞、可合法推进的实现方向**；路线 C 保持 BLOCKED 不继续；路线 A 不作为计划（仅作为可选的低优先级 UNKNOWN 收窄实验，非依赖）。

P4 前置与步骤（逐项需用户明确授权）：
1. **只读设备补证（连接后）**：`adb getprop ro.boot.verifiedbootstate/ro.boot.flash.locked/ro.boot.slot_suffix/ro.boot.bootloader/ro.boot.fused/ro.boot.secboot/ro.build.fingerprint`；若已 fastboot 模式仅 `fastboot getvar current-slot/unlocked/secure/partition-size:boot_a/abl_a/misc` 等只读集（不重启、不解锁）。确认当前仍解锁（历史 yes/orange）。
2. **EDL 受控验证准备→授权握手**：将合法包工具放 `windows-toolkit\tools\edl\` 与 `tools\firmware\zui15\`，先 `-DryRun` 校验哈希；获明确授权后再跑 `-DryRun -ProbeDevice`（Sahara 上传+只读 6 LUN GPT），保存全日志；确立恢复判据。**未获授权不进入 EDL/不跑 Sahara/fh_loader。**
3. **备份与回滚**：备份当前 `boot_a`（需要已解锁与可行只读手段）、保存 ZUI 15.0.485 恢复包哈希清单，制定恢复流程；验证 EDL 恢复路径前不做任何写入。
4. **Linux 测试载荷（获写入授权后）**：优先使用 U-Boot 项目已验证的自定义 v2 boot image 打包形态验证 ABL→载荷路径；再测试**直接 mainline Linux `Image` 经原厂 ABL 启动**（先离线检查 Image 头/gzip/AVB footer `partition_size=100663296`/`Algorithm NONE`，解锁态；观测 `dtbo_a` overlay 对 mainline DTB 的影响、DTB 标签匹配、KernelBase/KernelSize UEFI 变量、`/chosen` initrd/cmdline、显示/按键）。测试写入 `boot_a` 属破坏性操作，须单独明确授权，不自行执行。
5. **SD/USB 外置实验的条件**：仅当获得可用可加载外部 ESP 的引导链后（签名层解阻或 XBL 路径被证实），再按 `P3_EXTERNAL_BOOT.md` 顺序做 SD→USB 冷启探针（采 `sdcc:`/`USB host:`/`SCHG`/`PORTSC` 日志）；当前不改 PMIC index。
6. **产物与仓库**：保留可复现脚本（`~/build/artifacts/openabl/p3/workfiles/`）；若内核产物更新则重打包 ESP 并更新哈希；不提交专有二进制；不修改共享脚本与其他项目。

**结论**：七份报告已完成；三条路线中 A 不可依赖（原厂 ABL 无 EFI 加载入口）、C 签名 BLOCKED、B 为当前唯一可合法推进的路线（但需解锁态确认 + 备份/回滚 + 受控写 boot_a 授权）。P3 至此停止，等待 P4 指令。
