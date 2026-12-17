# P3 EDL 恢复验证准备计划 — TB-J716F

性质：**准备文档**。本阶段未进入 EDL、未运行 Sahara/QSaharaServer、未运行 fh_loader、未做任何持续存储写入。实际 Sahara 上传与 Firehose 握手须另行向用户申请明确授权。

## 1. 已确认（文件/工具/脚本核对）
- 原厂 ZUI 15.0.485 包：NixOS `~/Downloads/TB_J716F_ZUI_15.0.485.7z`（3,678,697,560 B，审计已复核）；工具包 `D:\TB-J716F_los24\windows-toolkit`。
- 固定哈希（与 `manifests\firmware-zui15-0485.sha256`、`manifests\edl-tools.sha256` 一致，P2 复算）：
  - `prog_firehose_ddr.elf` 709,768 B：`6ab0bfbec3eed9a5415731ea2760cbb8406d183cd0c273f0677ae522086064ae`（ELF64/AArch64，entry 0x148157a8）
  - `prog_firehose_lite.elf` 709,656 B：`81d7b65eb9b6b666e1ef8bf28583fd0de5d8172157b92fc5b791cb551da9d3a2`（不同构建，仅备用；主流程用 DDR）
  - `QSaharaServer.exe` 176,128 B：`42a5cdd3daa1798099625962a569a72656f28dd7d408be0e532bb12ee35ec4aa`
  - `fh_loader.exe` 561,152 B（PE 串 Base Version 19.06.10.18.44）：`dea55ec366c9b9a85c6b16b91b6796d8bace3c834850d7307ae17cacb91c5145`
  - `contents.xml` 67,585 B：`0ff051bf50632eed9bb9c6bec509c20b85cd99eccdad6fda871ceb899126638d`
- 工具落位：`windows-toolkit\tools\edl\` 目前仅 README；`Find-EdlTools` 期望该目录存在 `QSaharaServer.exe` 与 `fh_loader.exe`，`tools\firmware\zui15\` 需放合法解压的包 `image\`（`contents.xml`、`rawprogram*`、`prog_firehose_ddr.elf` 等）；工具包不随仓库分发。固件目录/工具非 ASCII 或含空格路径会触发便携性检查（脚本提示用普通目录）。
- 脚本版本：工具包 `$script:ToolkitVersion = '2.1.0-rc1'`（`lib/Common.ps1:5`），PowerShell 5.1+，UTF-8 输出。

## 2. `-DryRun -ProbeDevice` 具体行为（只读探测，仍含握手动作）
入口 `scripts/02-Flash-Stock.ps1`：
1. `Test-FirmwarePackage` 按固定 manifest 校验固件（GPT 布局、受保护分区不被写、危险 XML 拒绝，:65-71）。
2. `-DryRun` 单独（无 `-ProbeDevice`）：仅校验并退出（:73-78）。
3. `-DryRun -ProbeDevice`（:80-97）：
   - `Select-9008Port` 只接受 Windows PnP 中 **VID_05C6&PID_9008** 的 `(COMx)` 端口；找不到或指定端口错直接报错（`lib/DeviceEdl.ps1:4-65`）。
   - `Find-EdlTools` + `Assert-EdlToolHashes` 校验 QSaharaServer/fh_loader 哈希，`Assert-NoConflictingEdlProcesses` 拒绝 QFIL/fh_loader/QSaharaServer/QPST 等运行中（`DeviceEdl.ps1:67-101`）。
   - `Invoke-SaharaUpload`：`QSaharaServer.exe -p \\.\COMx -s 13:<image>\prog_firehose_ddr.elf`（`DeviceEdl.ps1:103-124`），**这一步会跑 Sahara 握手并把 programmer 上传到设备 RAM**（不写持久化存储，但改变 RAM 运行态；脚本含针对 0 字节/重复上传的提示）。
   - `Read-DeviceGptViaEdl`：生成 6 LUN 只读读取 XML（`<read SECTOR_SIZE_IN_BYTES="4096" physical_partition_number="N" start_sector="0" num_partition_sectors="34" filename="gpt_lunN.bin"/>`，`DeviceEdl.ps1:126-137`），`Test-EdlXmlIsReadOnly` 硬性拒绝任何非 `read` 元素/非法文件名，再调 `fh_loader --sendxml=<read-gpt.xml> --search_path=<probe/device-gpt> --memoryname=ufs --noprompt --loglevel=1`（`DeviceEdl.ps1:139-210`）；校验每 LUN 34×4096=139,264 字节，解析 GPT 并 `Assert-DeviceLooksLikeTbJ716f`（LUN 数量/容量特征）。
   - 完成后打印「DRY-RUN + ProbeDevice 完成…未写入任何分区」并退出，不调用任何写 XML，不传 `--erase`/`-S`，不引用 WIPE/BLANK。
- 日志规范（实际执行时）：工具包 `Initialize-Toolkit` 建 `windows-toolkit\logs\run-<yyyyMMdd-HHmmss>-02-stock\`（`lib/Common.ps1:50-57`），`Invoke-Process` 把每条命令的 stdout/stderr 落为 `NNN-<label>.stdout.txt`/`.stderr.txt`（`Common.ps1:171-188`），另有 `toolkit.log`；探测产出的 `gpt_lun0..5.bin` 在 `run-.../probe/device-gpt/`。建议只在确认 9008 端口枚举出现后、获用户授权时执行；执行前确认工具/镜像目录哈希、记录 port、版本、包哈希；结束后不重启设备（探测本身不改状态，但设备已进 9008 需用户决定退出方式）。

## 3. 原厂完整恢复流程（供参考，本阶段绝不执行）
- 官方 `.cmd`/02 脚本：关机按音量+插 USB 进 9008 → QSaharaServer `-s 13:prog_firehose_ddr.elf` → `fh_loader --port=\\.\COMx --search_path=<image> --contentsxml=<image>\contents.xml --setactivepartition=1 --memoryname=ufs --showpercentagecomplete --zlpawarehost=1 --noprompt --loglevel=1 --reset`。
- 主流程写 GPT/引导链/super/boot 等并清 userdata；不引用 `*_WIPE_PARTITIONS`/`*_BLANK_GPT`（后者清零 devinfo 会重新上锁）。`rawprogram4` 只实写 `abl_a`，`abl_b` 由 `backup_partition` 语义决定（P2 未证是否补齐）。
- 成功判据：exit 0 + 输出含 `All Finished Successfully` + 不含 `ERROR/FAILED/Protocol upload failed`；失败不重试。

## 4. 风险 / 阻塞项
- 未获用户授权前不得运行 Sahara/fh_loader；本轮无设备连接状态确认（P2 设备缺席，P3 等待 Agent 2 只读复核）。
- 历史 2026-11-05 成功是二级证据（工具包 logs 无原件）；本轮不能把准备文档等同于握手/恢复已验。
- Programmer 是否需 Lenovo 签名/授权、Sahara 协议版本要求只能实机握手验证；不得把文件齐全当恢复能力。

## 5. 下一阶段工作（需授权后）
1. 用户确认设备连接状态与是否允许 9008 探测。
2. 将合法解压的 QSaharaServer/fh_loader/prog_firehose_ddr.elf 放入 `tools\edl\`，解压 ZUI 包 image 到 `tools\firmware\zui15\`，跑 02 脚本的 `-DryRun`（无设备校验）先验哈希。
3. 获明确授权后，运行 `-DryRun -ProbeDevice`（含 Sahara 上传 + 只读读 6 LUN GPT），保存 `logs\run-*` 全量日志与 gpt bin，按本报告规范归档到仓库外。
4. 依据探测结果再评审全量恢复验证（另行授权，涉及写机/清数据告知）。
