# J716F OpenABL Agent Instructions

## Project identity

- Repository: `wanfanggreat/j716f-openabl`
- Upstream: `OpenHandheldCollective/OpenABL`
- Device target: Lenovo Xiaoxin Pad Pro 2021, TB-J716F
- SoC: Qualcomm SM8250
- Development host: Windows
- Build host: NixOS
- Device adaptation branch: `j716f/tb-j716f-port`

This repository is a public fork. Keep the upstream `main` branch as a clean synchronization baseline. Device-specific work belongs on `j716f/tb-j716f-port` or short-lived branches based on it.

## Target architecture

OpenABL is a modified Qualcomm ABL firmware, not a second-stage loader placed after the stock ABL.

The intended boot architecture is:

- XBL loads the device-adapted OpenABL firmware.
- Android continues through OpenABL's Qualcomm Android boot path, preserving the device's native boot-image, verified-boot and recovery behavior.
- Linux uses OpenABL's UEFI boot manager and standard EFI loading paths (BLS entries, UKIs, or the default EFI boot file), with the Linux kernel's EFI stub.
- U-Boot is not part of the intended production boot path. The existing `j716f-u-boot` repository is historical/reference material only and must not be modified by this project.

Do not describe OpenABL as an application chain-loaded by the stock ABL.

## Critical compatibility rules

- Upstream listing SM8250 as a supported chipset does **not** prove TB-J716F board compatibility.
- A successful generic `sm8250` build does **not** prove that the resulting image is signed, accepted, or safe to flash on TB-J716F.
- Verify the target board's ABL format, ELF/MBN metadata, signing policy, platform identifiers, partition geometry, A/B behavior, and recovery route before proposing any write.
- Do not transplant ABL images, DTBs, panel settings, or board configuration from another SM8250 device without evidence.
- Preserve Android's native boot path. Do not introduce a custom Android boot-image loader unless a documented device requirement makes it unavoidable.
- Keep the distinction between SoC-level build support, board-level firmware compatibility, and complete peripheral support explicit in reports.

## Safety and firmware handling

- P1 is read-only with respect to the tablet and its partitions.
- Never flash ABL, change GPT, alter A/B slot metadata, erase `misc`, or modify Android boot partitions without a separately reviewed recovery plan and explicit user authorization.
- Do not assume EDL recovery is available merely because a package contains programmer files. Verify the exact Firehose programmer, device authorization requirements, and a tested recovery procedure.
- Keep original vendor firmware, proprietary binaries, signing material, device identifiers, and extracted firmware images outside this public repository.
- Do not commit firmware dumps, signed device images, private keys, programmer binaries, or other proprietary/restricted artifacts.
- Store local analysis data in ignored local directories. Reports committed to this public fork must contain only information appropriate for public release.

## Build rules

- Windows is the development and device-flashing host.
- NixOS is the build host.
- Follow the directory and workflow conventions in `Porting/DEVELOPMENT.md`.
- Inspect the existing shared scripts before using or changing them. Do not break workflows for other repositories.
- The upstream `build.sh` currently uses a Docker-based Linux/amd64 build environment. Do not assume that a native Nix build or a guessed `shell.nix` is equivalent.
- Preserve upstream source pins and build logic until an evidence-based porting change is required.
- A generic `./build.sh sm8250` artifact is for build validation only until target-specific signing and compatibility are established.

## Git rules

- Do not commit device adaptation work to `main`.
- Do not force-push.
- Keep upstream synchronization separate from device adaptation commits.
- Do not rewrite upstream history or remove upstream files to make this fork look like a standalone project.
- Use focused commits with descriptive messages.
- Before editing an upstream file, identify why the device port needs the change and record the upstream behavior being changed.

## Agent coordination

- Main agent owns task decomposition, decisions, integration, and final reporting.
- Maximum parallel subagents: 3.
- Parallelize independent read-only investigations (upstream source, stock firmware, build environment).
- Avoid concurrent edits to the same files.
- Record evidence, source paths, commit IDs, commands, and unresolved questions. Do not turn assumptions into facts.

## Required reporting style

Use concise Chinese reports organized as:

1. 已确认
2. 尚未确认
3. 证据与位置
4. 风险 / 阻塞项
5. 下一阶段工作

Prioritize technical correctness and reversibility over speed.
