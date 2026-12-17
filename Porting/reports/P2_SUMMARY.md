# P2 综合结论 — TB-J716F OpenABL 兼容性闭环

依据五份 P2 分报告（签名兼容、设备状态、EDL 恢复、Linux 存储、板级适配）+ P1 基线（`b8ec565`、构建 SHA256 `cfa2c829…449c`）。全程只读/离线：未刷 ABL、未改 GPT/misc、未进 EDL、未跑 Sahara/fh_loader。

## 九问结论（CONFIRMED / LIKELY / UNKNOWN / BLOCKED）
1. **能否合法兼容 Secure Boot 链？BLOCKED（当前证据）**——OpenABL 产物签名为全 0xFF 假签名、链为公开测试链 `qtestsign … NOT SECURE`，无法锚定融合根；无 OEM 私钥的合法路径未获证据支持。
2. **是否需要特殊签名/原厂授权？LIKELY 需要**——除非本机 fuse 状态显示工程/测试模式（本轮无设备，未证）；禁止伪造/绕过。
3. **ABL 镜像格式是否兼容？CONFIRMED**——四镜像同为 MBN v6，逐段 SHA384 全 PASS、同 ELF 结构/入口；偏差：@16 语义、OEM meta 全零、FV 512KiB vs 136KiB（XBL 是否校验均 UNKNOWN）。
4. **EDL 恢复是否可靠？文件层 CONFIRMED、真机层 UNKNOWN→待验**——包文件齐全、哈希自洽（与清单一致）；历史实机成功仅文档自述二级证据（本地无原始日志，包内 port_trace 为无关旧厂商日志）；本轮握手未验，`abl_b` 是否由 EDL 补齐未证。完整恢复的“可信度”评级：离线证据强、实机复现待授权验证（见 EDL 报告四级表）。
5. **Linux 首启存储方案？推荐外置可移除 ESP**：SD(D) 优先、USB(A) 次之（零内部写入）；userdata 镜像(B) 限可清机；新建内部 ESP(C) 最后，树内无安装器接线（`GptInstallAfterUserdata` 仅库函数）。
6. **Android 原生启动能否保留？LIKELY（设计层面）**——OpenABL 保留高通原生链（BootLinux/AVB/槽位），但须以实际能进 XBL 的 ABL 为前提；当前签名层 BLOCKED，故整体亦 BLOCKED 于签名。
7. **需改哪些 OpenABL 文件？板级小改，未定（证据到位前不动）**：可能涉及 `Core/Soc.c`（qcom,kona 模型可见，属宽化、建议不改）、显示旋转默认、USB SCHG PMIC index（须日志证据，禁止盲改）。签名问题不在树内可解范围。
8. **是否需新增 J716F 专用设备配置？LIKELY 需要（若能进链）**：板级三头号未证点=旋转 270° 猜测、VBUS=SCHG@PMIC1 vs SMB5@PM8150B(sid2)、按键 scan code 译码；PanelLines 不得移植他机值。
9. **是否存在无法绕过的技术阻塞？是——当前为签名信任层**：格式已全等，但假签名+公开测试链在 fuse 锁定量产机上按 qtestsign 自述会被拒绝。这是唯一决定性阻塞；其余（DTB 模型、旋转、VBUS）均为可实验项。

## 设备与恢复（摘要）
- 设备三接口缺席（BLOCKED 于连接）：adb/fastboot 走 SDK 全路径皆空、PnP 无 VID_05C6；报告内附连接后只读命令清单（getprop/getvar，禁止写命令）。
- EDL 恢复流程（官方形态）：Sahara ID13 上载 `prog_firehose_ddr.elf` → fh_loader `--contentsxml --setactivepartition=1 --memoryname=ufs --reset`；主流程绝不引用 WIPE/BLANK XML（会清 devinfo 重锁）。工具包预写只读读 GPT+容量校验设计真实可复现，但本轮未执行。

## P3 具体实施计划（分步授权门）
1. **设备只读补证（需连接）**：adb getprop（版本/slot_suffix/bootmode/verifiedbootstate）+ fastboot getvar 只读集（current-slot/unlocked/各 abl·boot·vbmeta·dtbo 分区尺寸）；misc 尾 4KiB 无 root 保持 BLOCKED。
2. **EDL 受控握手验证（单独授权）**：枚举 9008 端口 → 02 脚本 `-DryRun -ProbeDevice`（Sahara 上传 + 只读读 6 LUN GPT）保存全日志；据此确认 programmer 接受性/授权要求，并判定 abl_b 补齐行为（仍只读探测，不写）。
3. **签名路线评审（外部决策）**：基于 fuse/模式证据决定是否可探 test-boot；若需 OEM 授权，列为外部协调项；任何路径不造假签名、不绕过安全启动。
4. **Linux 首启实验（签名层解阻后）**：D(SD)→A(USB) 外置 ESP 冷启，采集 sdcc:/usb:/splash 日志、按压矩阵、菜单方向手测；DTB 先 firmware-default，后验自带 sm8250 DTB 模型命中（`\dtbs\qcom`）。
5. **板级代码（证据到位后）**：旋转、VBUS、按键译码逐项定性后以 `j716f/tb-j716f-port` 小步提交；保持上游构建逻辑不动，专有固件不出仓库。

## 停止条件
报告齐（5 份 + 本综合）；不刷 ABL、不改 A/B/GPT/misc/boot 分区、不做 OpenABL 实机启动测试。进 EDL 或任何改变设备状态的操作，先请求用户确认。

**P2 总评：格式层已闭环 CONFIRMED；信任层 BLOCKED；恢复文件层 CONFIRMED、真机层 LIKELY 但待验；Linux 存储路线已定（外置优先）；板级三项待实机日志。等待 P3 指令。**
