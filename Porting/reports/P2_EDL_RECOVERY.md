# P2 EDL / Firehose 恢复能力审计 — ZUI 15.0.485 9008 包

范围：离线文件审计 + 既有工具包文档核对。本轮未进 EDL、未运行 Sahara/fh_loader、未做任何设备写操作。置信度分开判级，不得互相外推。

## 1. 已确认（离线证据）

### 包完整性（本轮复算）
- 包 3,678,697,560 字节（NixOS `~/Downloads/TB_J716F_ZUI_15.0.485.7z`），清单 192 文件（image 119 / tool 70 / 根 3），与 P1 计数口径差异仅目录项。
- Programmer 新鲜解压复算：`prog_firehose_ddr.elf` 709,768 B，SHA256 `6ab0bfbec3eed9a5415731ea2760cbb8406d183cd0c273f0677ae522086064ae`；`prog_firehose_lite.elf` 709,656 B，`81d7b65eb9b6b666e1ef8bf28583fd0de5d8172157b92fc5b791cb551da9d3a2`，与 P1 及工具包清单一致；均为 ELF64/AArch64 entry `0x148157a8`、phnum 14。ddr 与 lite 大小差 112 B 但逐字节 528,511（约 74%）不同，系不同构建（共同前缀仅 137 B ELF 头）。
- `contents.xml` 67,585 B，SHA256 `0ff051bf…638d`；`product_name=SM8250_SDX55.LA_TN.2-0_2-0`、`chipid=SM8250_SDX55M`；两条 device_programmer（DDR/LITE，均 minimized=true）；全文无 `*_WIPE_PARTITIONS`/`*_BLANK_GPT` 引用。
- XML 全集：`rawprogram0-5_unsparse.xml`（program 数 35/5/5/7/63/12，全 4096 扇区；LUN4 空写入项最多，含 b 槽与设备唯一分区）、`patch0-5.xml`（每 LUN 26 条 GPT 主/备更新）、`provision_*.xml`×5（工厂一次性 UFS provision，contents 零引用、正常流程不执行）。37 个 XML 哈希与工具包清单全量一致（0 不符）。
- 关键槽位语义：`rawprogram4` 只实写 `abl_a=abl.elf`，`abl_b filename=""`、`devinfo filename=""`；contents 定义 abl 为 `fastboot=abl_a backup_partition=abl_b`。**EDL 能否据此补齐 abl_b 本轮未证明。**
- 工具：`QSaharaServer.exe` 176,128 B、`fh_loader.exe` 561,152 B（PE 串 Base Version 19.06.10.18.44），哈希与 `manifests\edl-tools.sha256` 一致；`toolkit\tools\edl\` 目前仅 README，正式使用须先拷入包内工具。本轮未执行。
- 官方流程（包内根 `.cmd`）：音量+插 USB 进 9008 → QSaharaServer `-s 13:<prog_firehose_ddr.elf>`（Sahara 镜像 ID 13=programmer，无独立 sahara 配置 XML）→ fh_loader `--contentsxml --setactivepartition=1 --memoryname=ufs --showpercentagecomplete --zlpawarehost=1 --noprompt --reset`；与工具包 `02-Flash-Stock.ps1`/`DeviceEdl.ps1` 一致。
- 包内 `port_trace.txt` 是厂商旧痕迹（fh_loader 19.06.25 串、36.469 s、100%、All Finished Successfully），与本项目记录无关、版本串亦不同，不得混计。

### 历史实机成功（二级证据）
- 工具包 `docs\02-STOCK-EDL.md:132-153` 自述：2026-11-05 从缺 `super` 的损坏 GPT 经 9008 恢复至 ZUI 15.0.485（fh_loader 225.5 s、100%、All Finished Successfully，启动后 `super -> /dev/block/sda17`、电量 68%）；`06-VERIFICATION.md:47-49` 另有 01 备份/02 只读探测 PASS 两行。
- 脚本复现设计真实：固定哈希复验、固定 contents.xml、预写只读读 6 LUN GPT + 容量核对（硬性拒绝非 read XML）、写后判据 exit0 + All Finished + 无 ERROR/FAILED、失败不重试。

## 2. 尚未确认
- Programmer 是否需 Lenovo 签名/授权：XML 扫描无 anti-rollback/fuse/auth 字样、无 sahara 配置；但元数据无 ≠ 设备不要求，PBL/XBL 强制与否只能实机握手验证（本轮禁做）。
- Sahara 协议版本需求无文件层依据（QSaharaServer 无版本串；fh_loader 两版本串不一致）。
- abl_b 全量恢复、实机 GPT 一致性、活动槽、misc 尾部——未读设备。
- 2026-11-05 原始日志本地找不到：工具包 `logs\` 同期记录全是 1 秒 mock，`06-VERIFICATION.md` 引用的备份目录不存在；`VERSION.txt` 自述 E21 E2E 未重跑。

## 3. 证据与位置
- 包侧复算/清单、XML 解析结果存仓库外临时目录与 NixOS `/tmp/p2-edl-audit*`；文档脚本：`windows-toolkit\docs\02-STOCK-EDL.md`、`docs\06-VERIFICATION.md`、`scripts\02-Flash-Stock.ps1`、`lib\DeviceEdl.ps1`、`manifests\*.sha256`。

## 4. 风险 / 阻塞项
1. 设备未连接 + 握手禁区：handshake-possible 未验证。
2. 包内 WIPE XML 会以 `zeros_33sectorS.bin` 清 `devinfo`（→重锁）及 abl/storsec 等；BLANK_GPT 写空表——主流程不引用，人工误选灾难级。
3. abl_b 恢复路径未证：不得外推“双槽已恢复”。
4. 历史成功无原件日志，仅文档自述。

### 置信度分级
| 命题 | 评级 |
|---|---|
| files-complete | 高（本轮已验、与 P1 印证） |
| tools-runnable | 中低（仅哈希级；未执行、版本存疑、工具待拷入） |
| handshake-possible | 未验证（无设备且禁握手） |
| full-restore-verified（本轮） | 否 |
| 历史真实成功 2026-11-05 | 二级证据（文档自述；包内 port_trace 是独立第三来源） |

## 5. 下一阶段工作
连接设备后：先枚举 9008 端口（不握手）；如获用户授权，再按 02 脚本 `-DryRun -ProbeDevice`（Sahara 上传 + 只读 GPT 探测）验证握手与 programmer 接受性，保存全日志；全量恢复验证须另行明确授权与数据清除告知。本报告不宣称完整恢复能力已被本轮验证。
