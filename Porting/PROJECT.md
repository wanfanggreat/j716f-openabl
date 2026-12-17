# TB-J716F OpenABL Port

## Project goal

Adapt OpenABL for Lenovo Xiaoxin Pad Pro 2021 (TB-J716F, Qualcomm SM8250) so the tablet can select between:

- Android, using the Qualcomm-native Android boot path.
- Mainline Linux / NixOS, using OpenABL's UEFI boot manager and EFI kernel-loading path.

The project adopts OpenABL's architecture. It does not continue the previous approach of making U-Boot load Android.

## Repository model

| Item | Value |
|---|---|
| Public fork | https://github.com/wanfanggreat/j716f-openabl |
| Upstream | https://github.com/OpenHandheldCollective/OpenABL |
| Upstream baseline | `main` |
| Device port branch | `j716f/tb-j716f-port` |
| Target board | TB-J716F |
| Target SoC | SM8250 |
| Development host | Windows |
| Build host | NixOS |

Keep `main` suitable for syncing from upstream. Put TB-J716F changes on the device port branch.

## Architecture decision

The project adopts the following architecture:

```text
Qualcomm XBL
    |
    v
TB-J716F-adapted OpenABL (Qualcomm ABL firmware)
    |
    +---- Android
    |       |
    |       +---- Qualcomm-native Android boot flow
    |             - existing Android boot partitions
    |             - verified boot
    |             - recovery
    |
    +---- Linux
            |
            +---- UEFI boot manager
                  - BLS entries
                  - UKIs
                  - default EFI boot file
                        |
                        v
                    ARM64 EFI Stub
                        |
                        v
                    Mainline Linux / NixOS
```

This is an architecture target, not a statement that TB-J716F compatibility has already been achieved.

## Scope

### In scope

- Audit upstream OpenABL and its SM8250 build path.
- Audit the TB-J716F stock ABL and firmware layout.
- Establish whether the upstream ABL build and signing path can target this board.
- Adapt board-specific input, display, storage, USB and device-model behavior where required.
- Boot the existing TB-J716F Mainline Linux kernel through EFI.
- Preserve the stock Android boot and recovery paths.
- Establish a reversible firmware deployment and recovery procedure.
- Maintain Windows development and NixOS compilation.

### Out of scope

- Continuing U-Boot Android boot handoff development.
- Replacing Android's kernel, boot image, vendor_boot, init_boot, DTBO or vbmeta as part of the initial OpenABL port.
- Uploading stock firmware or proprietary vendor binaries to this public repository.
- Treating another SM8250 device's ABL as a drop-in image for TB-J716F.
- Flashing before firmware compatibility and recovery have been established.

## Current baseline

- The repository is a public fork of OpenHandheldCollective/OpenABL.
- Upstream `main` is retained as the baseline.
- Device work starts from `j716f/tb-j716f-port`.
- The upstream README lists SM8250 among supported chipsets. This is SoC-level support only; TB-J716F board compatibility remains to be audited.
- The upstream build script's SM8250 case sets `SIGN=-v6` and `PVMFW=false`; the default kernel protocol setting remains enabled unless source changes are made. Re-check this against the exact commit being audited.
- The upstream build uses Docker with a Linux/amd64 container and fetches pinned EDK2, microui and qtestsign sources.

## Success criteria

1. A reproducible NixOS build of the unmodified upstream SM8250 target.
2. A documented comparison of upstream SM8250 assumptions against TB-J716F stock firmware.
3. A board-specific OpenABL image that is demonstrably accepted by the target boot chain.
4. Android and recovery continue to boot through the Qualcomm-native path.
5. Mainline Linux boots through EFI with the correct TB-J716F DTB and initrd.
6. A tested rollback path exists before routine firmware updates are attempted.

Do not mark a criterion complete without recorded evidence.
