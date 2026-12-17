# P3 Mainline Linux EFI 启动能力验证 — TB-J716F

性质：离线构建/配置审计 + QEMU(AAVMF) 离线验证 + 可复现测试介质制作。未写设备、未 `fastboot boot`、未改任何源码仓主分支。**QEMU 只证明通用 EFI 链可用，不能代替真机验证。**

## 1. 已确认

### 仓库实际状态（2026-12-17 快照，非 P2 二手提交）
- 内核仓 `~/build/src/j716f-mainline-kernel`：HEAD `583350f6b3d5418bdf7199c19981e3a7d8469884`（=`dev`/`origin/dev`；Makefile 7.3.1）；J716F DTS `arch/arm64/boot/dts/qcom/sm8250-lenovo-j716f.dts`：`model = "Lenovo Xiaoxin Pad Pro 2021"`、`compatible = "lenovo,j716f", "qcom,sm8250"`。
- 工程仓 `~/build/src/j716f-mainline-linux`：作业期间被外部构建任务推进，最终快照 `a1e8cc160d15b73b0d3a54ccc1e67601f8b56be0`（detached，=`origin/dev`）；本地裸仓 `dev`=`e4d7bcff`、`build/project`=`2e72ffe`；**GitHub `wanfanggreat/j716f-mainline-linux` 的 `dev`=`ec0b445` 不含本地 remote-build 工具链提交；GitHub `main`=`31910ef`**——仓库存在漂移，本报告绑定本地最终快照与产物。
- 生产配置 `packaging/arch/linux-j716f/config` SHA256 `cff0cbe8568494b205880a5dac83229923fd197b54ad89ce7b9aeba58282a458`（与最新产物 payload `config` 逐字节一致）。
- 当前主线设备启动路径仍是 Android boot image 格式（`j716f-bootimg` 生成 boot.header v2 + AVB NONE footer 写 `boot_a`），不是 EFI 启动；但内核配置已启用 EFI stub，可直接作 EFI 可执行。

### 内核配置与 Image（CONFIRMED）
- 关键配置（production `config`）：`CONFIG_EFI=y`、`CONFIG_EFI_STUB=y`、`CONFIG_EFI_GENERIC_STUB=y`、`CONFIG_EFI_ARMSTUB_DTB_LOADER=y`、`# CONFIG_EFI_ZBOOT is not set`、`CONFIG_BLK_DEV_INITRD=y`、`CONFIG_INITRAMFS_SOURCE=""`、`CONFIG_RD_GZIP=y`、`CONFIG_CMDLINE=""`、`CONFIG_ARM64_4K_PAGES=y`（非 16K/64K）、`VA_BITS=48`/`PA_BITS=48`、`# CONFIG_ACPI is not set`、`CONFIG_OF=y`、`CONFIG_NUMA=y`、`CONFIG_EFI_PARTITION=y`、`CONFIG_FAT_FS=y`、`CONFIG_VFAT_FS=y`、`CONFIG_SERIAL_AMBA_PL011(_CONSOLE)=y`、`CONFIG_VIRTIO=y`、`CONFIG_RANDOMIZE_BASE=y`。未出现 `ARM64_APPENDED_DTB`、`EFI_DT_FIXUP` 配置项。
- 生产产物（`kernel-20261217-150708-583350f6/payload`，`latest-kernel` 于打包时）：`Image` 29,280,768 B，SHA256 `cf826750459d79350c14511e543aea928aafc9011f1efc0417a08f58c8d5e375`；`j716f.dtb` 183,093 B，SHA256 `082e7baa5a43bbc502a4180525ed1cf851c71a113656dca338cab658a4ee49f6`（含 Lenovo Xiaoxin Pad Pro 2021/lenovo,j716f/qcom,sm8250）；release `7.3.1-sm8250-j716f-nixos20261217`；clang Android r584948b 22.0.1；618 modules。
- `Image` 头：`MZ`、e_lfanew `0x40`、`PE\0\0`、machine `0xaa64`、optmagic `0x20b`；ARM64 header `text_offset=0`、`image_size=0x1d70000`、`flags=0xa`、magic `ARMd`@0x38。→ **Image 本身就是 PE32+ ARM64 EFI stub 可执行文件，可直接作 `BOOTAA64.EFI` 加载**。（配置未开 `EFI_ZBOOT`，不是 zboot。）

### OpenABL EFI 加载/交接机制（源码核实）
- `Boot/LinuxBoot.c:158-206`：要求 PE，gzip 先解压，zstd/LZ4 拒绝，否则报 `not an EFI image (a kernel needs CONFIG_EFI_STUB)`；`LoadOptions` 转 UTF-16。
- initrd：`Boot/LinuxBoot.c:24-29,357-455` 通过 `LINUX_EFI_INITRD_MEDIA_GUID` 的 LoadFile2 供给，多文件拼接 4 字节对齐。
- 启动来源：BLS Type1 `\loader\entries\*.conf`、UKI `\EFI\Linux\*.efi`、默认 `\EFI\BOOT\BOOTAA64.EFI`；BLS 优先于 UKI（`Boot/BootEntries.c:114-261`、`Core/Bls.h:25-30`、`Efi/DefaultFiles.c:21-22,75-161`）。**默认 `BOOTAA64.EFI` 直启不带 initrd/options；带 initrd 的探针须走 BLS Type1 或 UKI。**
- DTB：条目的 `devicetree` 优先并校验，失败回退模型 DTB（`Boot/Booter.c:199-222`）；模型扫描目录 `\boot\grub`、`\dtbs`、`\dtbs\qcom`、`\dtb`、`\dtb\qcom`（`Efi/Models.c:26-28`）并按 `qcom,sm8250` 过滤（`Core/Soc.c:17`）；BLS overlays 未应用。
- 内存/运行时：`Efi/Handover.c` `HandoverPrepare`（669）及 SM8250 不在运行时缺口表（475-489）。

### QEMU + AArch64 UEFI 离线验证（CONFIRMED，仅 QEMU）
- 工具：nixpkgs qemu 11.1.2（`qemu-system-aarch64`）、AAVMF/EDK2 `edk2-aarch64-code.fd` + `edk2-arm-vars.fd`（edk2-stable202408 prebuilt），`-machine virt,acpi=off -cpu cortex-a57 -smp 2 -m 2048`。`acpi=off` 是本内核 `# CONFIG_ACPI is not set` 在 QEMU 下取 virt DT 所需（acpi=on 时 AAVMF 不提供 virt DT，内核在 QEMU-only NUMA 初始化崩溃，日志 `logs/qemu-test-acpion-emptydt-diagnostic.log`）；属 QEMU 测试条件，不证明板级。
- 测试内核（仅 QEMU 验证用，独立工作目录副本）：基于同一产物 OUT，仅改 `CONFIG_CMDLINE="console=ttyAMA0 earlycon=pl011,0x9000000 loglevel=7 initrd=initrd.cpio.gz"`+`CONFIG_CMDLINE_FROM_BOOTLOADER=y`，olddefconfig 另重算 host probe 符号（完整 diff 在 `kernel-provenance/qemu-test-kernel-config.diff`）；测试 Image SHA256 `b7a00525497a1dded3d059042ea3b05ced5023b767be915cde5f538f46d76edd`。**仅 QEMU 测试件，不应刷设备。**
- 结果（`logs/qemu-test-initrd-acpioff.log`，QEMU rc=0）：AAVMF `BdsDxe` 加载启动 `Boot0001` → 内核 `7.3.1-sm8250-j716f-p3qemu`、`Machine model: linux,dummy-virt`、`efi: EFI v2.7 by EDK II`、`efi: ... INITRD=0xbcb43f18 ...`、`Unpacking initramfs...`、`Run /init as init process`；探针输出 `P3_QEMU_INIT_START`、`P3_QEMU_CMDLINE`、`P3_QEMU_VERSION`、`P3_QEMU_DT_MODEL: linux,dummy-virt`、`P3_QEMU_INITRD_OK`，随后 `reboot: Power down`。证明 GPT/FAT32 ESP → `\EFI\BOOT\BOOTAA64.EFI` → EFI stub → 内核 → ESP 内 initrd 文件加载 → 静态 `/init` 执行。
- 生产 Image 直启验证（`logs/qemu-prod-image-acpioff.log`，QEMU rc=0）：canonical ESP 内 `\EFI\BOOT\BOOTAA64.EFI` 为生产 Image（`cf826750…`），AAVMF 直接启动；内核 `7.3.1-sm8250-j716f-nixos20261217`、`efi: EFI v2.7 by EDK II`、virtio-blk 见 `vda`/`vda1`，随后 `VFS: Cannot open root device "" ... error -19` → `Kernel panic ... unknown-block(0,0)`（无 BLS options/initrd/root=，属预期）。证明生产 Image 本身是合法 PE32+ EFI stub，可被 UEFI 从 GPT FAT32 ESP 加载启动。
- 限制：initrd 在 QEMU 由 EFI stub `initrd=` 文件路径加载（同树测试内核）；OpenABL 生产路径是 LoadFile2（源码已核，QEMU 直启无法测）。QEMU 未验证 OpenABL BLS/LoadFile2/DTB handoff、SDCC/USB、面板/按键；不涉及真机。

### 可复现测试介质（CONFIRMED）
- 产物根（NixOS）：`~/build/artifacts/openabl/p3/`；Windows 同步：`D:\work\artifacts\openabl\p3\`（含 `j716f-esp.img` 128MiB 镜像与 `README.md`/`SHA256SUMS`/logs/workfiles/provenance 等小文件；镜像哈希双端一致）。
- `j716f-esp.img`：134,217,728 B（128 MiB），SHA256 `c9e3047170c315aa6576c8ed351e73282272edb7425ac6ed44198af1f25e4dfd`（`.sha256`）。GPT(512B 扇区，ESP 起始 LBA 2048，类型 C12A7328-…，卷标 J716FESP) + FAT32。内容：
  - `\EFI\BOOT\BOOTAA64.EFI` = 生产 Image（`cf826750…`）；`\linux\Image` 同；
  - `\initrd\probe-initrd.cpio.gz`（1,535 B，SHA256 `a174dec9…`；`/init` 静态 aarch64，打印标记后 poweroff，不碰内部存储）；
  - `\dtbs\qcom\sm8250-lenovo-j716f.dtb`（`082e7baa…`）；
  - `\loader\loader.conf`（default j716f*/timeout 3）；`\loader\entries\j716f-probe.conf`（BLS Type1：`linux /linux/Image`、`initrd /initrd/probe-initrd.cpio.gz`、`devicetree /dtbs/qcom/sm8250-lenovo-j716f.dtb`、console options 含 `p3_probe=1`）；
  - `\README-P3.txt`。
- 用法：SD/USB 整卡/整盘 offset 0 写镜像（`dd if=j716f-esp.img of=/dev/sdX bs=4M conv=fsync`，不要写分区节点）。生产根需替换 `\initrd\probe-initrd.cpio.gz` 为真实 initramfs 并更新 `options`（探针 initrd 不含模块，不是生产根）。未构建 UKI，使用 BLS Type #1（OpenABL 支持）。
- 产物目录含 `README.md`、`SHA256SUMS`、`repo-state.txt`、`kernel-provenance/`（身份/config/diff/hashes）、`logs/`（QEMU 日志、efi-image-info、esp-listing）、`workfiles/`（init.c、构建/打包脚本、loader 配置、probe-init）。

## 2. 尚未确认（UNKNOWN）
- 真机 OpenABL EFI 链（签名层 BLOCKED，P2）与菜单/BLS/LoadFile2/DTB handoff 的实际行为；QEMU 仅通用链。
- 生产 Image 在真机运行所需模块/initramfs/根（本阶段只做探针与构建验证）。
- 项目仓与 GitHub `dev` 漂移后续同步策略（本报告绑定 `kernel-20261217-150708-583350f6` / `a1e8cc16` / `583350f6`）。

## 3. 证据与位置
- 产物：NixOS `~/build/artifacts/openabl/p3/`（`README.md` 完整命令、`logs/*`、`kernel-provenance/*`、`SHA256SUMS`）；工作目录 `~/build/work/p3/`；内核产物 `~/build/artifacts/kernel-20261217-150708-583350f6/`。
- 源码/文档：OpenABL `Boot/LinuxBoot.c`、`Boot/BootEntries.c`、`Efi/DefaultFiles.c`、`Efi/Models.c`、`Core/Soc.c`、`Boot/BootManager.c`；内核 `drivers/firmware/efi/libstub/*`、`drivers/of/fdt.c`；项目 `packaging/arch/linux-j716f/config`、`docs/*`。

## 4. 风险 / 阻塞项
- QEMU 的 `acpi=off`/`linux,dummy-virt`/测试内核 `CONFIG_CMDLINE` 改动均为测试条件，不能外推板级；QEMU 成功不是“TB-J716F 已可 EFI 启动”。
- 内核默认 EFI 启动（无 BLS initrd）会因无 root= panic，属预期；真机 OpenABL 需走 BLS/UKI 携带 initrd/options。
- 128 MiB 镜像已同步 Windows `D:\work\artifacts\openabl\p3\j716f-esp.img`，`Get-FileHash` 复核 SHA256 `C9E3047170C315AA6576C8ED351E73282272EDB7425AC6ED44198AF1F25E4DFD` 与 NixOS 原件一致；小文件（README/logs/workfiles/provenance/哈希清单）亦已同步。产物哈希绑定 150708 产物，若后续有新内核需重跑 `workfiles/p3_mk_esp.sh`。
- 真实外部启动仍受签名（OpenABL 不可刷）与 SDCC/USB 未证制约，见 `P3_EXTERNAL_BOOT.md`。

## 5. 下一阶段工作
- 保留可复现构建/ESP 脚本；真机仅作只读/受控实验（需授权）：
  - SD 优先/USB 次之的外部 ESP 探针实验（经 OpenABL 时，先解决签名层；当前 BLOCKED）。
  - 原厂 ABL 路线的真机测试（boot_a 写入）按 `P3_ANDROID_BOOTIMAGE_LINUX.md` 另行授权，先备份/回滚验证。
