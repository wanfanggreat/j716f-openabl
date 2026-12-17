# P1 兼容性差距 — OpenABL SM8250 ↔ TB-J716F

依据：上游源码审计、ZUI 15.0.485 原厂包只读审计、NixOS 原样构建基线（均已落盘为同目录另三份 P1 报告）。状态定义：✅确认兼容 / ❌确认不兼容 / 🟡大概率兼容证据不全 / ❓未知需实验。本阶段未写任何设备分区。

## 1. 已确认
- 构建可复现：基线 commit `32a26a2` 在 NixOS 原生 amd64 Docker 下 `./build.sh sm8250` 原样成功，产物 532,480 字节、SHA256 `cfa2c829…449c`，已拉回 `D:\work\artifacts\openabl\` 验哈希一致（构建环境报告）。SM8250 参数确切值：`-v6`、PVMFW 关、kernel protocol 开（`DISABLE_KERNEL_PROTOCOL=0`）、无额外 FEATURES（上游审计报告）。
- 几何尺寸吻合：原厂 `abl_a/abl_b` 各 1 MiB、`misc` 1 MiB（扇区 4096），满足上游 512 KiB FV 镜像、双槽 1 MiB、misc 末 4 KiB 设置存储三项硬假设的**尺寸**面；上游产物 532,480 < 分区 1 MiB。
- 架构面吻合：上游为高通 ABL 本体加菜单补丁，Android 走原厂 `LoadImageAndAuth`/`BootLinux`、AVB 与槽位机制不变，Linux 走标准 EFI（Boot####/BLS/UKI/默认文件 + EFI stub + initrd + DTB 选择），与本项目目标架构一致（上游审计报告 §4-6）。

## 2. 差距表（逐项状态）

| 项 | 状态 | 证据 / 缺口 |
|---|---|---|
| 构建复现（NixOS Docker amd64，原样） | ✅确认兼容 | 构建成功且哈希已验（`cfa2c829…449c`）；未改上游文件 |
| abl 分区尺寸（1 MiB 双槽） | ✅确认兼容（尺寸） | 原厂 GPT：abl_a/b 各 256×4096（固件报告）；上游产物 532,480 < 1 MiB |
| misc 尺寸（≥1 MiB，末 4 KiB 空闲） | 🟡大概率兼容 | 原厂 misc 正好 1 MiB；但 Android 是否占用尾部 4 KiB 未核（上游假设前 64 KiB） |
| ABL 镜像格式（MBN 版本/段布局） | ❓未知 | 原厂 abl.elf 仅 151,552 字节、自有段结构、MBN 头未解析；上游为 512 KiB 强制 FV。XBL 对 FV 布局期望未核 |
| 签名接受性（qtestsign `-v6` vs 原厂 Lenovo 证书链） | ❓未知（P2 头号阻塞） | 原厂仅字符串级证书证据（Lenovo Root/Attestation CA）；MBN 版本未解析；自更新/recovery 路径要求与在装 ABL 同 MBN 版本，首装须 fastboot 且需 XBL 接受测试签名——均无证据 |
| XBL→ABL handoff（入口/设备信息/分区表期望） | ❓未知 | 上游补丁靠钩子进入 `LinuxLoaderEntry` 并禁用原厂 `GetMemoryLimit()`；J716F XBL 构建差异未比对（手头无 XBL 补丁点证据） |
| A/B 槽位语义 | 🟡大概率兼容 | 双槽存在且等大、包内同镜像刷两槽；当前活动槽、misc 与 Android A/B 关系未读设备确认 |
| Android 原生启动/verified boot/recovery | 🟡大概率兼容 | 上游设计即保留原生链（`BootLinux`、AVB 参数、recovery 透传）；但禁用 `GetMemoryLimit`、VB cmdline 注入等改动在 J716F 上未经启动验证 |
| Linux EFI 启动链（Boot####/BLS/UKI/EFI stub/initrd） | 🟡大概率兼容 | 全为标准路径，代码级确证；但无 ESP 分区、无 vendor_boot：须自建 ESP（写分区）或走 boot 分区 UKI 路线，属 P2 设计项 |
| DTB/model 匹配 | ❓未知 | 要求 root `compatible` 含 `qcom,sm8250`；J716F 精确 model 串须取自其 DTB（主线树，只读引用）；BLS overlays 上游未应用——若 J716F 条目依赖 overlay 则不兼容，未核 |
| 显示/面板（旋转猜测、PanelLines） | ❓未知 | 自动旋转对竖屏猜 270°，J716F 面板朝向未知（有手动档位兜底）；PanelLines 表无 Lenovo 条目，背光关行功能在 J716F 上无数据，不可移植他机参数 |
| 按键（PWR/VOL→菜单语义） | ❓未知 | 假设高通 keypad 扫描码；J716F 经 XBL 上报未经证 |
| UFS 存储发现（LUN/块大小/ESP 扫描） | 🟡大概率兼容 | 上游走通用 BlockIo/SimpleFileSystem；J716F 为 UFS（4096 扇区已确证），但 LUN 枚举、userdata 内嵌镜像路径未在 J716F 验证 |
| USB host（SM8250 配方：PMIC1 SCHG VBUS、DWC3、USB-config rev≥0x10005） | ❓未知 | 配方为 SoC 级；J716F PMIC/XBL revision 是否匹配未知，offsets 运行时探测、失败关闭 |
| SD 卡 / 通用 SDCC 补丁 | 🟡大概率兼容 | 通用补丁全芯片运行（含 SM8250 XPC）；是否命中 J716F 的 XBL 代码模式未知，属运行时图案依赖 |
| EDL(9008) 恢复 | 🟡大概率可用（未实测） | programmer 与全套工具/描述文件齐全，且有既往实机成功自述（二级证据）；授权要求、握手、成功率须受控实机验证后才可作回滚依据 |
| 固件自更新（tag/MBN 门） | ❌（原厂 ABL 上不可用，设计使然） | 在装 ABL 无 OpenABL tag 即拒绝 staged 更新；首装必须 fastboot。非缺陷，是部署顺序约束 |

## 3. 证据与位置
- 上游参数与启动链：`Porting/reports/P1_UPSTREAM_AUDIT.md`（含 `build.sh:49,104-130`、`Abl/openabl.patch`、`OpenAblMenu.c`、`BootManager.c` 等行号）。
- 原厂尺寸/格式/签名字符串/GPT/EDL 文件集：`Porting/reports/P1_STOCK_FIRMWARE_AUDIT.md`。
- 构建复现与哈希：`Porting/reports/P1_BUILD_ENVIRONMENT.md` §5；产物实物在仓库外 `D:\work\artifacts\openabl\`（532,480 字节，SHA256 `cfa2c829b4960ed874ba49da76aa22571d30fa802926d841623dc3af7aef449c`）。
- 本报告不含专有二进制；原厂哈希仅作对照元数据。

## 4. 风险 / 阻塞项
1. **签名/MBN 兼容（头号阻塞）**：原厂 MBN 版本未知；若非 v6 或 XBL 不接受 qtestsign 测试签名，当前 `-v6` 产物不可刷。须先离线解析原厂 `abl.elf` MBN 头（版本/sw_id/cert 链），再决定签名版本或签名路线。
2. **无已验证回滚**：EDL 仅文件齐全 + 二级自述；任何落盘前须受控验证 9008 恢复（授权、线材、端口），并明令禁用 `*_WIPE_PARTITIONS`/`*_BLANK_GPT` 描述（会清 devinfo）。
3. **板级外设全未知**：面板旋转、按键、USB PMIC 配方、DTB model 串均无 J716F 证据；禁止从他款 SM8250 设备移植参数。
4. **无 ESP/vendor_boot**：Linux 落地形态（新建 ESP 分区 vs boot 分区 UKI）涉及写分区决策，须与恢复方案一并评审。
5. XBL handoff 与 FV 布局期望差异：原厂 ABL 仅 151,552 字节 vs 上游 512 KiB FV，须核实 XBL 加载器对 abl 内容的期望后再谈镜像形态。

## 5. 下一阶段工作（P2 建议范围，待指令）
1. 离线补齐原厂证据：NixOS 本地重解压仓库外工作区，独立复算 xbl/firehose/gpt_main4/tz 哈希并解析 MBN 头（abl/xbl），判定签名版本与上游 `-v6` 的关系；只读读设备 GPT/misc 确认活动槽（单独授权）。
2. EDL 受控实机验证设计与执行（单独授权）：核实 programmer 授权与 Sahara/fh_loader 全链，再定回滚判据。
3. 部署路线设计：优先 test-boot（内存先行、菜单可见再落盘）方案，明确 fastboot 首装双槽顺序与变砖恢复步骤；评审 ESP 新建 vs boot 分区 UKI，并评估 misc 尾 4 KiB 与 Android 共存。
4. 板级证据采集计划：J716F DTB（model 串/panel 节点/rotation）、按键映射、PMIC/USB 配方核对方法（stock DTB、XBL 日志、受控启动实验），逐项过后再改板级代码。
5. P2 代码范围预估：若 MBN/签名兼容，预期改动集中于显示旋转默认值、DTB model、可能的按键/USB 适配与分区几何常量；上游构建逻辑（`build.sh`/`fetch.sh`/`abl.sh`）保持不动，板级改动置于 `j716f/tb-j716f-port` 独立提交。

**结论**：移植在构建与架构层面可行、几何尺寸吻合上游假设；决定成败的是签名兼容、XBL handoff 与板级外设三类未知。P1 结束，等待 P2 指令；未写设备、未刷机、仓库无专有固件。
