# P1 原厂固件审计 — TB-J716F ZUI 15.0.485

只读审计：未写任何设备分区、未刷机、未修改固件包；解析在仓库外完成，本报告仅含尺寸/哈希/元数据，不含专有二进制。

## 1. 已确认

### 包
- 位置：NixOS 构建机 `~/Downloads/TB_J716F_ZUI_15.0.485.7z`（Windows 侧未找到该包，`Downloads` 与 `D:\work` 均无）。
- 大小 3,678,697,560 字节，SHA256 `95dbeb259b52606dfdf6e19c053a19a1ea60e519f72fb8d43a7b498902f8f1c9`。
- 7z（LZMA2+BCJ，Solid），195 条目：`image\`（120）、`tool\`（71）、`notice.txt`、`port_trace.txt`、刷机脚本。
- 既有分析目录 `~/tb_j716f_zui15` 仅存 catalog 与反编译 `meta.json`，无原始镜像文件（引用原件已不存在）；逐字节复核须在 NixOS 本地重解压到仓库外目录。

### ABL
- `image\abl.elf`：151,552 字节，SHA256 `694e55a6bb205e3bd31cf803dbc29bc6ee1d1ea40435c3e96ed79559cdf04e1d`（Windows 流式实算与既有 manifest 及 NixOS meta 三方一致）。
- ELF 实解析：ELF32、小端、ARM(40)、EXEC、entry `0x9fa00000`、phoff=52、phnum=3、shoff=0（无 section headers）；LOAD 段 offset 12288、vaddr `0x9fa00000`、filesz=139,264、align 4096，尾部 0xFF 填充；前 2 个 PT_NULL phdr 字段异常（疑 Qualcomm 扩展/签名段，未定性）。
- 签名（仅字符串级证据）：内嵌证书主题 `Lenovo Root CA`、`Lenovo Attestation CA`、`Lenovo Company`、`Lenovo Attestation Cert(for sm8250 pad)`。**MBN 头字段（version/sw_id/hw_id/cert 链）未解析，签名版本与 qtestsign 兼容性无证据，不断言。**
- 映射（`contents.xml:735-737`）：`abl.elf` → `fastboot=abl_a`、`backup_partition=abl_b`（LUN4，两槽各 256×4096=1 MiB）。包内仅一份 `abl.elf` 刷两槽，两槽内容按包构造相同（推断）。

### XBL 与平台标识
- `image\xbl.elf`：3,506,680 字节，SHA256 `d665a97c8b53288575a8720095e1032f1c8c29c49c9a716158013bf9a50e1088`（manifest + meta `sha256_match=true`；ELF64/AArch64、EXEC、entry `0x148157a8`）。`xbl_config.elf` 92,568 字节，SHA256 `da722c906d65b3b06f47c13f43f63ee0797a519a9a955ffba86edee808fcd1b4`（meta 分类存疑待复核）。
- 映射（`contents.xml:121-172`）：`BOOT_BINARY xbl.elf`，`fastboot_complete=xbl_a`、`backup_partition=xbl_b`，build_id `BOOT.XF.3.2-00315-SM8250-2`，路径含 `SM8250LAA/LAB`。分区：xbl_a（LUN1）/xbl_b（LUN2）各 896×4096=3,670,016；xbl_config 各 32 扇区。
- 平台文本证据（`contents.xml:75-77`）：`product_name=SM8250_SDX55.LA_TN.2-0_2-0`、`chipid=SM8250_SDX55M`，各组件 `chipset=sm8250`。MBN sw_id/hw_id 未解析，平台 ID 以 ELF/MBN 实证为准仍属未确认。

### GPT / 分区（扇区大小 4096，`rawprogram0_unsparse.xml:4` 全条目声明）
| LUN | 分区 | 字节 |
|---|---|---|
| 0 | misc | 1,048,576（256 扇区） |
| 0 | recovery_a / recovery_b | 各 104,857,600 |
| 0 | super | 8,589,934,592 |
| 0 | vbmeta_system_a/b | 各 65,536 |
| 0 | userdata | 余量（分卷 userdata_1..10） |
| 1/2 | xbl_a/b、xbl_config_a/b | 3,670,016 / 131,072 |
| 4 | abl_a/b | 各 1,048,576 |
| 4 | boot_a/b | 各 100,663,296 |
| 4 | dtbo_a/b | 各 25,165,824 |
| 4 | vbmeta_a/b | 各 65,536 |

- **无独立 `recovery` 分区**（仅 recovery_a/b）、**无 vendor_boot、无 ESP 分区**（清单 + contents.xml 全文核对）。
- GPT 镜像齐全：`gpt_main0-5` 各 24,576、`gpt_backup*` 各 20,480、`gpt_both*` 各 45,056、`gpt_empty*` 各 24,576（empty 六份哈希全同）。二进制未直接解析，尺寸以 partition-layout TSV（95 分区）+ rawprogram XML 为据；`gpt_main4.bin` 与实机 GPT 一致性未验证。

### Firehose / EDL 恢复集（文件齐全 ≠ 本次实测）
- `prog_firehose_ddr.elf`：709,768 字节，SHA256 `6ab0bfbec3eed9a5415731ea2760cbb8406d183cd0c273f0677ae522086064ae`（ELF64/AArch64，与 xbl 同入口）；`prog_firehose_lite.elf`：709,656 字节，SHA256 `81d7b65eb9b6b666e1ef8bf28583fd0de5d8172157b92fc5b791cb551da9d3a2`。`contents.xml:146-151` 定义为 `device_programmer`。
- 工具齐全（`tool\` 71 项）：QSaharaServer、fh_loader、emmcswdownload、QPST 系列；描述集齐全：`rawprogram0-5_unsparse.xml`、`patch0-5.xml`、`provision_*.xml`（含三星/东芝/eMMC 变体），另有 `*_WIPE_PARTITIONS` / `*_BLANK_GPT`（工具包明示禁用，误用会清 devinfo 致重锁）。
- 二级证据（非本次验证）：既有工具包文档自述 2026-11-05 实机 9008 恢复成功。本审计未做设备测试，EDL 授权要求/成功率未验证。

### MBN 样本（NixOS meta，均 ELF 包裹）
tz.mbn 3,190,848（ELF64/AArch64、entry `0x14680000`）、aop.mbn 203,376（ELF32）、hyp.mbn 449,416（ELF64，memsz>filesz）、cmnlib/cmnlib64、devcfg、uefi_sec、storsec、multi_image。用途仅作格式对照，不移植。

## 2. 尚未确认
- XBL/Firehose/TZ 等 SHA256 未逐文件独立复算（manifest + meta `match=true` + CRC/大小对照；solid 块中段文件在 Windows 经网络盘流式提取阻塞，ABL 已实算）。
- MBN 头字段、签名版本、qtestsign `-v6` 与原厂链兼容性——无证据，P2 关键未知。
- 设备实际 GPT / 当前活动槽 / misc 与 Android A/B 关系——需单独授权的只读读设备流程，本审计未触设备。
- `j716f-restore` 既有回滚包未开包盘点。
- EDL 实机可用性（programmer 授权、Sahara 握手）仅二级自述。

## 3. 证据与位置
- `ssh nixos sha256sum/stat/find`（包哈希与路径）；Windows `7z l -slt` 清单；Python 流式解析 `abl.elf`（仓库外）；`contents.xml`、`rawprogram0_unsparse.xml`、`partition-layout-tb-j716f.tsv`、`firmware-zui15-0485.sha256`（本机工具包目录）；NixOS `~/tb_j716f_zui15/native/archive/image/*/meta.json`。

## 4. 风险 / 阻塞项
- 签名兼容性未定：原厂 ABL MBN 版本未知；上游 `-v6` 产物能否被 XBL 接受为首要 P2 阻塞项（须 MBN 解析 + test-boot 设计）。
- EDL 恢复未实测：任何落盘试验前须先以受控流程验证 9008 路线（仅文件齐全不足）。
- 无 ESP/vendor_boot 分区：Linux EFI 路线须新建 ESP（写分区）或用 boot 分区 UKI 路线——P2 设计决策。
- abl.elf 仅 151,552 字节、段结构定制（厂商自有 FV 远小于上游 512 KiB 假设）：上游塞入 512 KiB FV 的镜像虽小于 1 MiB 分区，但 XBL/ABL 加载器对 FV 布局的期望须核实，不能想当然。
- 两槽同镜像推断未经独立文件比对。

## 5. 下一阶段工作
1. NixOS 本地（仓库外）对 xbl/firehose/gpt_main4/tz 独立复算哈希并解析 MBN 头（sw_id/hw_id、cert 链、版本），判定与上游 `-v6` 的关系。
2. 授权后只读读设备 GPT/misc，确认活动槽与实机 GPT。
3. EDL 路线受控实机验证设计（单独授权），再谈写入方案。
