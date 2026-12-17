# Windows / NixOS Development Workflow

## Host responsibilities

### Windows: development and flashing

| Path | Purpose |
|---|---|
| `D:\\work\\j716f-openabl\\` | Working source clone |
| `D:\\work\\tools\\` | Shared tools; inspect before changing |
| `D:\\work\\scripts\\` | Shared host scripts; inspect before changing |
| `D:\\work\\artifacts\\openabl\\` | Retrieved build artifacts |

Windows is the source-editing, Git interaction, artifact inspection, and eventual device-flashing host.

### NixOS: compilation

| Path | Purpose |
|---|---|
| `~/repos/j716f-openabl.git` | Bare Git repository / build-side mirror |
| `~/build/src/j716f-openabl` | Working build clone |
| `~/build/env/openabl` | Project-specific build environment |
| `~/build/artifacts/openabl` | Build outputs and logs |

NixOS is the compilation host. Build artifacts must remain separate from source files.

## Git remotes

The intended logical remotes are:

- `origin`: the user's public fork, `wanfanggreat/j716f-openabl`.
- `upstream`: `OpenHandheldCollective/OpenABL`.

The NixOS bare-repository and working-clone remote layout must follow the already-proven dual-machine workflow used by the user's other projects. Inspect the existing setup scripts and Git remotes before configuring it; do not guess or overwrite existing remote URLs.

## Branch policy

- `main`: upstream synchronization baseline; do not develop device changes here.
- `j716f/tb-j716f-port`: main TB-J716F integration branch.
- Short-lived branches may be created for isolated work and merged into the device port branch.
- Never force-push.
- Do not push experimental changes to `main`.

## Build environment

The upstream OpenABL build script currently:

- Requires Git and Docker.
- Runs the firmware build in a Linux/amd64 container.
- Fetches pinned EDK2, microui and qtestsign sources into `build/`.
- Builds a selected chipset, with `sm8250` listed as a target.
- Writes signed build outputs and SHA-256 files under `build/out/`.

Before writing a Nix expression or replacing the container workflow:

1. Inspect the installed NixOS Docker-compatible runtime and service state.
2. Check whether linux/amd64 execution is native or emulated.
3. Run the upstream build unchanged as a baseline.
4. Record the exact source commit, tool versions, command, logs and artifact hashes.
5. Only then decide whether a native Nix build environment is useful.

Do not introduce a project-specific `shell.nix` containing guessed dependencies. If a Nix development shell is later justified, keep it isolated under `~/build/env/openabl` and document its exact purpose.

## Artifact flow

1. Edit and commit on Windows.
2. Push the selected device-port branch to GitHub.
3. Synchronize the same commit to the NixOS build-side repository using the established workflow.
4. Build from a clean, identified commit.
5. Keep logs, output ELF files and SHA-256 files under `~/build/artifacts/openabl`.
6. Retrieve artifacts to `D:\\work\\artifacts\\openabl\\`.
7. Verify commit identity, file size and SHA-256 before any further use.

A successful compile is not evidence that the image is safe or compatible to flash on TB-J716F.

## Shared assets

The existing `D:\\work\\tools\\` and `D:\\work\\scripts\\` directories are shared with other projects.

- Read existing scripts before use.
- Do not rename, delete, or replace shared tools.
- Prefer project-local wrappers for OpenABL-specific behavior.
- If a shared script must change, preserve backward compatibility and report the exact diff.

## Local-only material

Keep the following outside the public Git repository:

- Original ZUI15 9008 package and extracted vendor firmware.
- ABL, XBL, GPT and partition dumps.
- Firehose programmer binaries and authorization material.
- Signed device-specific firmware images.
- Device logs that contain serial numbers or other identifiers.
- Large build outputs and temporary source downloads.

Use local ignored directories or paths outside the repository. Never commit these materials to the public fork.
