# P1 构建环境报告 — Windows / NixOS 双机

## 1. 已确认

### 分工与流程（文档与实况一致）
- Windows：编辑/Git/产物拉回/将来刷机。会话目录为 `D:\work\j716f-openabl` 的 linked worktree（capricorn），主克隆在 `main@550129e`、worktree 在 `j716f/tb-j716f-port@32a26a2`，均干净（`Porting/DEVELOPMENT.md:7-23`）。
- NixOS：编译。布局 `~/repos/j716f-openabl.git`（bare）、`~/build/src/j716f-openabl`（工作克隆）、`~/build/env/openabl`、`~/build/artifacts/openabl`。U-Boot 既有同构布局（`~/repos/j716f-u-boot.git` 等）证明该模式已通。
- 共享脚本（`D:\work\scripts\`，已通读）：`setup-repo.sh`（u-boot 专用，远端名 `build`，仅新克隆时 push）、`pull.sh`（ssh/sftp 拉 artifacts + sha256 校验，u-boot 文件清单专用）、`flash.sh`（与构建无关）。无 rsync、无 openabl 引用；OpenABL 须用项目级 wrapper，不改 u-boot 默认值（`DEVELOPMENT.md:80-83`）。
- `D:\work\tools\` 为 U-Boot/启动镜像工具（avbtool、mkbootimg 等），无 openabl/docker 工具。`D:\work\artifacts\openabl\` 审计时不存在。

### Git 远端与同步（P1-1 已完成）
- `origin` = fork `wanfanggreat/j716f-openabl`；`upstream` = `OpenHandheldCollective/OpenABL`（审计时未配置，主代理已补加；`git ls-remote upstream main` = `550129e…`，与 fork `main` 一致）。
- 新增 `build` = `nixos:repos/j716f-openabl.git`（ssh 别名 `nixos`，Tailscale）；已 push `main` 与 `j716f/tb-j716f-port`，bare 侧 `ls-remote` 核实两分支 SHA 与本地一致。注意 bare 的 HEAD 初始指向不存在的 master，克隆时需显式 checkout（已在构建侧处理；建议后续在 bare 上 `git symbolic-ref HEAD refs/heads/main`，未执行）。

### NixOS 主机（ssh 只读探针确认）
- NixOS 26.11、内核 6.18.66、x86_64 原生 amd64（非模拟）；Docker 29.9.3 服务端运行中（overlayfs、cgroup2），socket 属主 `root:docker`，构建用户在 docker 组，无需 sudo。与 `build.sh:75-79` 的 `reclaim()`（容器 root 写 bind-mount 后 chown 回收）设计匹配。
- git 2.56.1、bash、sha256sum 在 PATH；内存 30Gi（可用约 26Gi），home 盘可用约 138G。
- 未发现 podman（不需要，上游用 Docker）。

### Windows 本机（非构建路径，已确认不可行）
- git 2.56.1.windows.1；无 docker/podman（CommandNotFound）；wsl.exe 存在但无发行版；两克隆处 `build/` 均不存在。本地构建不可行且非预期路径。

### 上游构建脚本要求（`build.sh`、`Scripts/fetch.sh`）
- 需 git + 可用 `docker info`；在 `ghcr.io/tianocore/containers/fedora-40-dev:latest`（linux/amd64）上叠加 `glibc-devel.i686`、`fonttools==4.67.0` 与 edk2 pip 依赖（`build.sh:21,68,89-100`）。
- 固定拉取 edk2/microui/qtestsign 并打 `Abl/openabl.patch`（pin 见上游审计报告）。
- 末尾在主机调用 `Scripts/build-recovery-flashable.zip`，硬性要求主机 `zip`（其 `:15` 检查）。

### CI 替代路径
- `.github/workflows/build.yml`：`v*` tag / 手动触发，`ubuntu-latest`、240 分钟超时，构建 job 只读 token；拉取源按 pin 哈希存 `sources` 预发布缓存复用；构建全部芯片并上传 release。可用作回退，但不替代本地“记录确切 commit/工具版本/日志/哈希”的基线要求。

## 2. 尚未确认
- NixOS 出站网络中 ghcr/CodeLinaro/GitHub/dnf/PyPI 的可达性在审计时未验证；P1 构建尝试中已部分验证（见下）。
- EDK2 树与构建磁盘占用、首次构建时长未测（构建中）。
- `upstream` 远端已配但从未 fetch（本地无 `refs/remotes/upstream/*`）。

## 3. 证据与位置
- 文档：`Porting/DEVELOPMENT.md:9-23,54-72`、`AGENTS.md:52-54`。脚本：`D:\work\scripts\{setup-repo.sh,pull.sh,flash.sh}`（全通读）。探针：`ssh nixos uname/os-release/docker --version/git --version/free/df/ls`；Windows `git remote -v`、`Test-Path build`、工具存在性检查。

## 4. 风险 / 阻塞项（审计时 BLOCKED，P1 搭建后更新）
1. NixOS 目录/bare 不存在（已由主代理新建：`~/repos/j716f-openabl.git`、`~/build/src/j716f-openabl`、`~/build/artifacts/openabl`、`~/build/env/openabl`）。
2. Windows 无 `build` 远端且 `setup-repo.sh` 写死 u-boot（已由主代理显式加远端并 push，未改共享脚本）。
3. NixOS 主机 PATH 无 `zip`（已解决：用户级 `nix profile add` 安装 zip 3.0；注意需 `--extra-experimental-features 'nix-command flakes'`，该机默认禁用 nix-command。替代方案本可为 `nix-shell -p zip`，未采用以免污染基线环境）。
4. 镜像/源码网络拉取未验证（已解决：构建成功，ghcr/CodeLinaro/GitHub 拉取均通，见下一节）。

## 5. P1 构建基线（已完成：成功）
- 基线 commit：`32a26a206354d5f46b544519a5d85d576c636d7e`（`j716f/tb-j716f-port`），NixOS 克隆 checkout 后 `git rev-parse HEAD` 核实一致，工作区干净。
- 环境搭建（主代理执行，均为新建/用户级，未改上游文件、未改共享脚本）：NixOS 建 `~/repos`、`~/build/src`、`~/build/artifacts/openabl`、`~/build/env/openabl`，`git init --bare ~/repos/j716f-openabl.git`；用户级 `nix profile add nixpkgs#zip`（zip 3.0，需 `--extra-experimental-features 'nix-command flakes'`）。
- 同步：Windows 加远端 `build=nixos:repos/j716f-openabl.git`，push `main` 与 `j716f/tb-j716f-port`，bare 侧 `ls-remote` 核实。NixOS 克隆至 `~/build/src/j716f-openabl` 并 checkout 基线 commit。
- 命令（原样构建）：`./build.sh sm8250`，日志输出至 `~/build/artifacts/openabl/build.log` 及树内 `build/abl-build.log`。
- 结果（2026-12-17，构建机本地时间）：成功。菜单程序 451 KiB（no extra features）；`SUCCESS: abl_signed-SM8250.elf`；尚未缓存的 `fedora-40-dev:latest` 镜像已拉取（digest `sha256:61a149ea…`），派生镜像 tag `openabl-build:110465390`；脚本汇总行：`abl_signed-SM8250.elf (520 KiB) sha256 cfa2c829b4960ed874ba49da76aa22571d30fa802926d841623dc3af7aef449c`，recovery zip 已生成。注：日志尾的 `BUILD_EXIT` 标记因启动命令的变量展开问题显示为字面量，不作退出码证据；以上行以 `build.sh` 自身 SUCCESS 行与产物/`.sha256` 为准。
- 产物（NixOS `build/out/`，已拉回 Windows `D:\work\artifacts\openabl\` 并复核）：
  - `abl_signed-SM8250.elf`：532,480 字节，SHA256 `cfa2c829b4960ed874ba49da76aa22571d30fa802926d841623dc3af7aef449c`（Windows `Get-FileHash` 与 `.sha256` 文件一致）
  - `abl_signed-SM8250.elf.sha256`：88 字节
  - `openabl-recovery-flashable-sm8250.zip`：353,909 字节
  - 日志：主机 `build.log`、树内 `abl-build.log`（853,325 字节，已拉回）
- 结论边界：通用 `sm8250` 构建成功仅证明上游在 NixOS/Docker 原生 amd64 下可复现编译，**不证明签名被 TB-J716F XBL 接受、分区/FV 布局兼容或可安全刷写**（板级兼容见差距报告）。
