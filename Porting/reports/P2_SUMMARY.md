# P2 综合结论 — TB-J716F OpenABL 兼容性闭环

依据：`P2_ABL_XBL_COMPATIBILITY.md`（签名/格式）、`P2_DEVICE_STATE.md`（设备未连）、`P2_EDL_RECOVERY.md`（恢复包）、`P2_LINUX_STORAGE_DESIGN.md`（存储选型）、`P2_BOARD_ADAPTATION.md`（板级）及 P1 四报告。本阶段只读：未刷机、未写分区、未进 EDL、未跑 Sahara/fh_loader。

## 1. 已确认（CONFIRMED）
- **镜像格式兼容**：原厂 abl/xbl/xbl_config 与 OpenABL 产物均为 MBN v6，哈希表/段布局/入口全等，逐段 SHA384 复核全 PASS（签名报告）。P1 的“MBN 版本未知”阻塞就此关闭；分区几何（abl 1MiB×2、misc 1MiB）亦已对齐。
- **EDL 文件侧完整**：ZUI 15.0.485 包 programmer/contents/37 XML/工具哈希复算自洽，官方流程（Sahara ID13 + fh_loader）与工具包脚本一致；含厂商旧日志（36.469s 成功，与本项目记录无关）。
- **Linux 存储路线有据**：SD/USB 外置 FAT32 ESP 零内部写入可作首启验证（存储报告）；SD 优先、USB 次之（VBUS 疑点见下）。
- **板级物理事实已取到 DTB 层**：RM69380 EDO 双 DSI cmd 面板、无 rotation 属性、cont_splash_region@9c000000、DWC3@0xa600000、PM8150 PON/physical 按键、PM8150B 侧 SMB5 VBUS 链、根 compatible `qcom,kona`（与 OpenABL `qcom,sm8250` 模型表不交叠）。

## 2. 关键问答（标记：CONFIRMED / LIKELY / UNKNOWN / BLOCKED）
1. **OpenABL 能否合法兼容 Secure Boot 链？** **BLOCKED**（当前证据）：qtestsign 产物签名为全 0xFF 假签名、链为公开密钥 NOT SECURE 测试链（PKCS#1，与原厂 PSS 链异源），v6 OEM meta 全零（含疑似 SW_ID 字段）、`@16` 语义偏差。融合量产机默认拒受与 qtestsign 自述一致。
2. **是否需要特殊签名/原厂授权？** **LIKELY 需要**，除非取证证明本机处于工程/测试模式（XBL 只验哈希）——无任何本机证据，不得假定。不伪造 OEM 签名、不绕过。
3. **ABL 镜像格式是否兼容？** **CONFIRMED**（除 @16 偏差与 meta 归零两处已标注）。
4. **EDL 恢复能力？** 文件完整性 **CONFIRMED**；工具可运行仅哈希级 **LIKELY**；握手 **UNKNOWN**（无设备、本轮禁做）；全量恢复本轮**未验**；2026-11-05 历史成功为二级证据（工具包 `logs/` 无原件日志复核）。另：rawprogram 只实写 abl_a，abl_b 补齐路径未证。
5. **Linux 首次启动存储？** SD ESP（方案 D）优先、USB（A）次之，皆零写入；B 限可清机，C 最后（且 `GptInstallAfterUserdata` 树内无安装接线，须自研 GPT 工具）。
6. **Android 原生启动保留？** 设计上 **LIKELY**（原生链路完整保留），实机未验；`GetMemoryLimit` 禁用等补丁行为待启动实验。
7. **需改哪些 OpenABL 文件？** 尚不到改代码阶段。格式层零改即可（v6 已对齐）；待取证后候选点：板级旋转默认值（或靠手动档）、模型表是否增补 kona（建议不改、走 firmware-default）、USB VBUS 策略（先取证再定，禁止盲改 PMIC index）、签名路线（qtestsign 之外须 OEM 授权或先证工程模式）。
8. **是否需新增 J716F 专用设备配置？** **UNKNOWN**，取决于实机实验（旋转/VBUS/按键三未证点）；PanelLines 无 Lenovo 条目、禁止移植他机 GPIO。
9. **不可绕过的技术阻塞？** 若设备为融合锁定量产机且无 OEM 授权路线，则签名层构成硬阻塞（BLOCKED）。Format 已清、接口层（EDL/设备）待授权取证。

## 3. 证据与位置
五份 P2 报告（本目录）+ P1 四报告；解析工作区在 NixOS 仓库外 `~/build/env/openabl/p2-work/`；产物在仓库外 `D:\work\artifacts\openabl\`。报告内不含专有二进制（仅哈希/偏移/证书主题）。

## 4. 风险 / 阻塞项
- 签名层硬阻塞（假签名+公开链）为当前唯一 BLOCKED 根因；设备未连使 fuse 状态、活动槽、实机 GPT、misc 尾部全 UNKNOWN。
- 进入 EDL 或任何改变启动状态的操作须另行向用户确认并明确授权范围。

## 5. P3 具体工作安排（待指令）
1. **授权后取证**：设备连接 → 只读 getprop/getvar 清单补齐设备状态；fuse/安全启动状态只读确认（决定签名路线）。
2. **EDL 握手验证**（单独授权）：Sahara 上传 prog_firehose_ddr + 只读 GPT 探测（02 脚本 `-DryRun -ProbeDevice`），保存全日志；确立回滚判据后再议任何写入。
3. **签名路线决策**：工程模式成立→test-boot（先内存后落盘）设计评审；否则须 OEM 授权/官方解锁渠道协调，树内不伪造。
4. **Linux 首启实验**：SD ESP 冷启（菜单方向、按压矩阵、sdcc 日志）→ USB ESP（VBUS/SCHG 日志链）→ 视结果定板级代码范围。
5. 本阶段完成即停，等待 P3 指令；不自行刷机/boot 测试。
