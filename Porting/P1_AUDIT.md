# P1 — OpenABL Upstream and TB-J716F Compatibility Audit

## Objective

Before implementing board-specific code, establish exactly what upstream OpenABL does for SM8250, what the TB-J716F stock firmware expects, and whether the existing Windows/NixOS workflow can reproduce the upstream build.

P1 is an audit phase. It must not write to the tablet or its partitions.

## Parallel work allocation

Main agent coordinates and integrates results. Maximum three subagents:

1. **Upstream source agent** — OpenABL source, build configuration, ABL/UEFI boot flow.
2. **Stock firmware agent** — TB-J716F ZUI15 package, ABL metadata, partition and recovery analysis.
3. **Build environment agent** — Windows/NixOS repository layout, Docker/amd64 build prerequisites, artifact workflow.

Agents must not edit the same files concurrently. Each returns evidence and unresolved questions to the main agent.

## P1-1: Upstream OpenABL source audit

Inspect the exact fork baseline and record its commit SHA.

Read at minimum:

- `README.md`
- `build.sh`
- `Makefile`
- `Scripts/fetch.sh`
- `Scripts/abl.sh`
- `Abl/openabl.patch`
- `Abl/QcomModulePkg/`
- `Boot/`
- `Efi/`
- `Linux/`
- `.github/workflows/build.yml`

Tasks:

1. Map the upstream build and source-fetch pipeline.
2. Record all pinned dependency URLs, tags and commit SHAs.
3. Trace the SM8250 case in `build.sh`, including signing version, PVMFW, kernel protocol, USB host stack and extra features.
4. Verify the actual value of `DISABLE_KERNEL_PROTOCOL` passed to the Qualcomm ABL build for SM8250; do not infer it from FreeABL or another fork.
5. Trace how OpenABL replaces the stock ABL menu and enters the Android boot path.
6. Trace Linux boot discovery: Boot#### variables, BootOrder/BootNext, BLS entries, UKIs and the default EFI path.
7. Trace kernel, initrd and DTB handoff, memory-map handling, ExitBootServices and relevant UEFI protocols.
8. Trace A/B slot handling, misc-partition settings, recovery, fastboot and EDL behavior.
9. Identify which SoC-specific quirks are implemented and which do not apply to SM8250.
10. Identify all assumptions that are chipset-specific versus board-specific.

Output:

- `Porting/reports/P1_UPSTREAM_AUDIT.md`
- Source paths and line references for every important conclusion.
- A concise list of code locations likely to need TB-J716F adaptation.

## P1-2: TB-J716F stock firmware audit

Use the locally available ZUI15 9008 package if present:

`~/Downloads/TB_J716F_ZUI_15.0.485.7z`

An existing extracted analysis directory may be available at:

`~/tb_j716f_zui15`

Verify actual paths before use. Do not assume the package is complete or current.

Tasks:

1. Inventory the package without modifying it.
2. Identify ABL A/B images and their source paths.
3. Record image sizes, hashes, ELF/MBN metadata, signing version, software ID, platform ID and other available identifiers.
4. Inspect GPT and partition metadata for ABL, misc, boot, dtbo, vbmeta, recovery and relevant EFI/Linux storage options.
5. Establish the active slot and the relationship between ABL A/B and Android A/B slots.
6. Identify the original XBL/ABL handoff assumptions that can be established from available artifacts.
7. Identify the exact Firehose programmer and whether EDL restoration is practically available; distinguish files present from a verified recovery path.
8. Keep all proprietary firmware and extracted binaries outside the public repository.

Do not write any partition, change slot metadata, or attempt a test flash.

Output:

- `Porting/reports/P1_STOCK_FIRMWARE_AUDIT.md`
- Local-only inventory and hashes where appropriate.
- Public report must not contain proprietary binaries or sensitive device identifiers.

## P1-3: Windows / NixOS build workflow audit

Tasks:

1. Inspect the existing dual-machine workflow used by the user's other repositories.
2. Confirm the actual Windows source path and NixOS bare/worktree paths.
3. Inspect existing shared scripts before invoking them.
4. Confirm the Docker-compatible runtime available on NixOS.
5. Confirm linux/amd64 container execution and whether emulation is involved.
6. Record NixOS, Docker/Podman-compatible runtime, Git and relevant tool versions.
7. Determine whether the upstream build can run unchanged.
8. If safe and practical, run a baseline build of the upstream `sm8250` target without modifying upstream build files.
9. Store logs and outputs outside tracked source files; record the exact commit and SHA-256.
10. Do not interpret a successful generic SM8250 build as proof of TB-J716F flash compatibility.

Output:

- `Porting/reports/P1_BUILD_ENVIRONMENT.md`
- Reproducible build command and any blockers.
- Artifact path, size and SHA-256 if a build succeeds.

## P1-4: Compatibility gap analysis

Compare upstream SM8250 assumptions with the TB-J716F evidence.

Cover:

- ABL image format, signature and platform identifiers.
- Qualcomm XBL-to-ABL loading expectations.
- A/B slots and partition geometry.
- UEFI protocols and runtime services.
- Display and panel initialization.
- Volume/power key input.
- UFS, USB host and external boot-source support.
- Device model and DTB selection.
- Linux EFI Stub, initrd and NixOS boot configuration.
- Android verified boot, recovery and fastboot.
- EDL recovery feasibility.

For every item use one status:

- Confirmed compatible
- Confirmed incompatible
- Likely compatible, evidence incomplete
- Unknown / needs experiment

Do not fill gaps with assumptions from other SM8250 devices.

Output:

- `Porting/reports/P1_COMPATIBILITY_GAP.md`
- Proposed P2 implementation scope and explicit blockers.

## P1 completion criteria

P1 is complete only when:

1. Upstream SM8250 build parameters are traced to source.
2. The Android and Linux boot paths are documented separately.
3. TB-J716F ABL metadata and partition layout are inventoried.
4. EDL recovery feasibility is assessed with evidence.
5. The Windows/NixOS build workflow is documented.
6. Compatibility gaps and unknowns are explicit.
7. No device partition has been written.
8. No proprietary firmware has entered the public repository.

## Restrictions

- No ABL flashing.
- No GPT changes.
- No changes to `misc`, boot, dtbo, vbmeta or recovery partitions.
- No edits to the upstream OpenABL implementation during the audit.
- No edits to `j716f-u-boot` or `j716f-mainline-linux`.
- No force-push.
- No vendor firmware or device-specific signed images committed to Git.

After P1, report findings and wait for the P2 implementation decision.
