# P3 Android Boot Image 启动 Linux 可行性分析 — TB-J716F

只读离线分析（原厂 `LinuxLoader.efi` 字符串/反汇编、ZUI 15.0.485 包内 boot/vbmeta/dtbo 解析、既有 U-Boot 项目实机文档对照）。本阶段未执行 `fastboot boot`、未刷 boot/recovery、未改分区。核心结论：**保留原厂 ABL 以 Android Boot Image v2 启动非 Android 载荷在机制上可行（U-Boot 已实机验证同路径，CONFIRMED）；直接 mainline Linux 为 LIKELY 未实测；但原厂 ABL 无 `fastboot boot`，无法零写入测试，必须写 boot_a（破坏性，需备份+授权+回滚），且锁定时 AVB 拒绝未签镜像。**

## 1. 已确认

### 原厂 ABL 的 boot image 加载路径
- 槽位/GPT：LinuxLoader 解析 GPT 槽位属性（`GetActiveSlot`、`Priority/Retry/Active/Success/unboot`、`MultiSlot`），按槽选 boot/recovery/dtbo/vbmeta；无 vendor_boot 分区（`Invalid vendor_boot partition. Skipping`）。
- 头解析：`ANDROID!`、`Image Header version`、`Kernel Size 1/2`、`Ramdisk Size`、`DTB Size`、`Vendor Ramdisk Size`、`Recovery Dtbo Offset/Size`、`Invalid image pagesize`、`Kernel Load Address`、`Ramdisk Load Address`、`Ramdisk Offset`、`Kernel Size Actual`/`Ramdisk Size Actual`。支持 v2 独立 DTB section。
- 解压与 64 位判定：`Decompressing kernel image…`、`Kernel mode check 32/64: … magic_64 (%x) KERNEL64_HDR_MAGIC`（ARM64 `ARMd` 0x644d5241）。U-Boot 项目已实机验证：boot.img v2 的 kernel 放入 **gzip 压缩 U-Boot**、DTB 放独立 section，原厂 ABL 解压并正常交接（`j716f.rst:224-233`）。
- DTB/DTBO：v2 DTB 区多 FDT 标签匹配（`Best match DTB tags`、`Exact DTB match found…`、`Single appended DTB found` 兼容路径、`qcom,msm-id`/`qcom,board-id` 依据）；`dtbo_a` 经 libufdt `ufdt_apply_overlay`/`ufdt_apply_multi_overlay` 叠加（`Dtbo hdr magic mismatch`、`Dtbo count = %u` 等）。U-Boot 实机已证 ABL 会将 `dtbo_a` overlay 应用到传入 DTB（要求 DTBO 兼容 fixups）。
- AVB：`LoadImageAndAuthVB2`、libavb `avb_slot_verify`、`vbmeta`、`ValidateVbmetaPublicKey`（`Use lenovo public key`）、`AppendVBCmdLine`；解锁态字符串 `State: Unlocked, AvbSlotVerify returned %a, continue boot`、`allow verification error`（解锁时允许校验错误继续启动）；锁定态未签镜像默认拒绝。
- Cmdline 与 FDT 交接：`UpdateCmdLine` 追加 `androidboot.*`（`slot_suffix`、`dtbo_idx`、`dtb_idx`、`verifiedbootstate`、`veritymode`、`fstab_suffix`、`keymaster=1` 等）；`/chosen` 写 `bootargs`、`kaslr-seed`、**`linux,initrd-start`/`linux,initrd-end`**、`rng-seed`；修补 `/memory`、`/mem-offline`、`/reserved-memory/splash_region` 等。最终 `ExitBootServices` 后跳内核；既有 U-Boot 项目文档记录交接态为 pass-through EL2、x0=DTB。

### 原厂 ZUI 15.0.485 镜像解析（CONFIRMED）
- `boot.img` 100,663,296 B，SHA256 `84cba57ff27e34669fa34d0b78d776ad621960898cdfbca3c70bcd4645043105`：`ANDROID!` header_version **2**、page_size 4096、os_version 解码 Android 11/2023-12；cmdline 含 `console=ttyMSM0,115200n8 earlycon=msm_geni_serial,0xa90000 androidboot.hardware=qcom … androidboot.usbcontroller=a600000.dwc3 … buildvariant=user`；kernel_size `0x25b2810`(39,528,464)、kernel_addr 0x8000；ramdisk_size `0x119289`(1,151,625)、ramdisk_addr 0x1000000；dtb_size `0x186126`(1,597,734)、dtb_addr 0x1f00000；header_size 0x67c。
  - kernel 载荷首为**原始 ARM64 Image**（ARMd@0x38，`code0=0x147e0000`、text_offset=0x80000、image_size=0x2d60000、flags=0xa）；ramdisk 为 **gzip**（1f 8b 08 00）；DTB 区为 4 个连续 FDT（kona v2.1/v2/v1 三张均 board-id 0 + 一张 rtic 小树）。
  - 尾部 AVB footer：`AVBf`，original_image_size 42,291,200，vbmeta_offset 0x2855000、vbmeta_size 0x380；`avbtool info_image`：Algorithm **NONE**，hash descriptor partition `boot`（Image Size 42,291,200、sha256）、release `avbtool 1.2.0`。
- `vbmeta.img`（8,192 B，SHA256 `bd76a1f1…`）：AVB0，公钥 sha1 `c2aefc2d…`，`SHA256_RSA4096`，**Flags 0**，Rollback Index 0；descriptors：chain `vbmeta_system`（location 2）、hash `boot`/`dtbo`/`recovery`、hashtree `odm`/`vendor`，build properties 多。
- `vbmeta_system.img`（4,096 B，SHA256 `1ec94a3f…`）：公钥 sha1 `cdbb7717…`，`SHA256_RSA2048`，Rollback Index 1701388800，**Flags 0**；hashtree `product`/`system`/`system_ext`。
- `dtbo.img`（8,388,608 B，SHA256 `400e56f9…`）：magic `0xd7b7ab1e`，total_size 2,703,419，entry_count 11，version 0；entry 1 为 TB-J716F board overlay。
- 锁定/解锁：此前历史日志显示 `unlocked:yes`、`verifiedbootstate=orange`（解锁态），与 LinuxLoader 的 Unlocked 继续启动分支一致；若重新锁定，自定义未签 boot image 预期被 AVB 拒绝。

### 既有 U-Boot 项目的实机验证（只读引用，作为同路径可行性的实机证据）
- 本项目（U-Boot）2026-12-02/03 已实机验证：在原厂 ABL（解锁态）下刷入 v2 自定义 `boot.img`（kernel=gzip 压缩 U-Boot、dtb=U-Boot DTB、header v2、page 4096、addr 同原厂布局、AVB `add_hash_footer --partition_name boot --partition_size 100663296 --algorithm NONE`），ABL 解压 kernel、传 initrd/cmdline/DTB、应用 `dtbo_a` overlay 并成功启动 U-Boot/Linux。
- 说明：该验证是“ABL → 自定义 v2 boot image（U-Boot 载荷）”的间接验证，不等于“ABL → 直接 mainline Linux Image”的实机验证。

## 2. 尚未确认（LIKELY / UNKNOWN / BLOCKED）
| 命题 | 评级 |
|---|---|
| 原厂 ABL 解析 boot image v2、加载 kernel/ramdisk/DTB、应用 dtbo overlay、AVB 分支、`/chosen` 传 initrd/bootargs | **CONFIRMED**（静态+stock 镜像+U-Boot 实机文档） |
| 原厂 ABL 启动非 Android 自定义 v2 boot image（如 U-Boot 载荷，解锁态） | **CONFIRMED**（U-Boot 项目实机 2026-12-02/03） |
| 直接把 mainline Linux `Image`/`Image.gz` 打成 boot.img v2 经原厂 ABL 启动 | **LIKELY**（ARM64 Image 协议/gzip/`/chosen` 兼容；未直接实机验证） |
| `fastboot boot` 临时 RAM 启动不写分区 | **BLOCKED/不支持**（`remote: 'unknown command'`，命令表无 boot） |
| 不替换 ABL、放独立空闲分区实现零写入 | **BLOCKED**（无空闲分区；recovery 非空闲会覆盖 recovery；boot_b 需切槽；SD/USB EFI 路线见 `P3_STOCK_ABL_EFI.md`） |
| 直接 mainline Linux 的 DTB/DTBO overlay 兼容、DTB 标签匹配、KernelBase/KernelSize UEFI 变量实值、initrd cmdline 行为 | **UNKNOWN**（需实机，本轮禁做） |
| 锁定状态刷入未签 boot image | 预期 **BLOCKED**（AVB 信任链；解锁态才允许校验错误继续） |

### ARM64 mainline 要求 vs 原厂 ABL 差异摘要
- ARM64 Image 需有效 64B 头（`ARMd`@0x38、text_offset/image_size/flags），2 MiB 对齐加载；gzip 压缩 kernel 受 ABL 支持（`Image.gz` 路线需要验证但报错串与 U-Boot 实测证明解压路径存在）。4 KiB 页与 2 MiB 对齐；x0=DTB 物理地址、EL2/EL1 pass-through；`/chosen/linux,initrd-start/end` 与 `bootargs` 传 initrd/cmdline。
- 差异风险：ABL 会向 DTB 应用 `dtbo_a` overlay（mainline DTB 无 downstream fixups 时可能需 `dtbo_a` 兼容或置空，未知）；DTB 区标签匹配依赖 `qcom,msm-id`/`board-id`（mainline sm8250-j716f DTB 无此属性时可能匹配失败，需验证）；ABL 追加大量 `androidboot.*` token（mainline 一般忽略）；Kernel window 的 UEFI 变量 `KernelBaseAddr/KernelSize` 真实值未采集（U-Boot 文档参考推断 0xA0000000/0x10000000，属 Gap/Inferred）。
- AVB：解锁设备上 LinuxLoader 允许 verification error 继续启动（既有 `unlocked:yes`/orange 记录）；写入自定义 boot image 前须确认当前仍为解锁态（设备未连接，本轮 BLOCKED）。

## 3. 证据与位置
- 静态：`~/p3-work/abl_fv/LinuxLoader.efi` 字符串/反汇编（`UpdateCmdLine`、`BootLinux`、libavb、`/chosen` 等）；stock `boot.img`/`vbmeta.img`/`vbmeta_system.img`/`dtbo.img` 解析（NixOS `~/p3-work/stock_img/…`，avbtool info_image + 自研解析，仅仓库外）。
- 既有实机文档（只读引用）：`~/build/src/j716f-u-boot/doc/board/qualcomm/j716f.rst`（boot.img v2 打包 `:149-174`、启动流程 `:224-260`、fastboot 状态/`fastboot boot` unknown command `:184-215`、无 vendor_boot/init_boot/bootconfig `:424-431`）；`j716f-android-geometry.rst:251-360`（ABL load geometry，Verified/Inferred/Gap 分层）；`j716f-zui-early-review.rst`（4KiB 页/入口态/pass-through）。Windows `D:\TB-J716F_los24` 既有只读记录（`fastboot boot` unknown command、`unlocked:yes`、orange、vbmeta flags=3 等）。
- 风险提示：原厂包 `abl.elf`（`694e55a6…`）与 U-Boot 项目文档设备 ABL dump 哈希（`4346cd5c…`）口径不同，报告中引用需标明来源。

## 4. 风险 / 阻塞项
1. **无 `fastboot boot`**：任何 boot.img 路线测试都得**真实写 boot_a/recovery**，不是 RAM-only；当前无已验证回滚握手（P2/P3 EDL 未实测）前不得写入。
2. 直接 mainline Image 未实测：dtbo overlay、DTB 标签匹配、Kernel 窗口变量、initrd/cmdline/显示/按键均需实机观测；建议先用 U-Boot 项目已证明的 v2 打包做法核对路径，但不得照搬 U-Boot 交接实现。
3. AVB/锁状态：锁定态未签镜像会被拒；需连接后只读确认 `secured`/`unlocked`/`verifiedbootstate`。
4. 原厂 ABL 反编译空壳树勿引用。

## 5. 下一阶段工作（待授权）
- 连接后只读确认当前 slot/解锁/分区状态（getprop/getvar 清单）；
- 完成备份方案 + EDL 受控握手验证后，才评审写入 boot_a 的首次实机实验（建议先使用已有实机证明的载荷形态，再逐步换 direct mainline Image）；
- 本轮未执行 `fastboot boot`、未写 boot 分区。
