# KernelSU Action

A GitHub Actions (and local / Docker) workflow that integrates KernelSU (and its forks), SUSFS, NoMount, Baseband-guard, LXC & Docker container support, and common patches into an Android kernel, producing a flashable AnyKernel3 package.

Assumes some familiarity with Android kernels.

## Warning :warning:

If you are not the kernel author, please keep KernelSU builds made from someone else's work to yourself rather than redistributing them. It is a matter of respecting their effort.

## Supported kernels

| Kernel | Status |
| --- | --- |
| `3.18` `4.4` `4.9` `4.14` `4.19` `5.4` | Non-GKI, fully supported (`3.18`/`4.4` support both GCC `USE_GCC_COMPILER=true` and Clang `USE_GCC_COMPILER=false`) |
| `5.10` `5.15` `6.1` `6.6` `6.12` `6.18` | GKI source trees, built with `make` |

> This builds a **source-integrated (built-in)** kernel. If all you want is the GKI loadable module (`kernelsu.ko`), use upstream's DDK flow instead.

### Example profiles (`3.18` – `6.18`)

| Kernel | Profile | Toolchain | Setup |
| --- | --- | --- | --- |
| `3.18` | [`config/nongki-3.18.env`](config/nongki-3.18.env) | GCC 4.9 / Clang `r416183b` | `rsuntk` + `path_umount` |
| `4.4` | [`config/nongki-4.4.env`](config/nongki-4.4.env) | GCC 4.9 / Clang `r416183b` | `rsuntk` + `path_umount` |
| `4.9` | [`config/nongki-4.9.env`](config/nongki-4.9.env) | Clang `r450784e` | `sukisu-nova` (`builtin`) + SUSFS |
| `4.14` | [`config/nongki-4.14.env`](config/nongki-4.14.env) | Clang `r450784e` | `sukisu-nova` (`builtin`) + SUSFS |
| `4.19` | [`config/nongki-4.19-susfs.env`](config/nongki-4.19-susfs.env) | Clang `r450784e` | `sukisu-nova` (`builtin`) + SUSFS |
| `5.4` | [`config/nongki-5.4.env`](config/nongki-5.4.env) | Clang `r450784e` | `sukisu-nova` (`builtin`) + SUSFS |
| `5.10` | [`config/gki-android12-5.10.env`](config/gki-android12-5.10.env) | Clang `r510928` | `kernelsu-next` + SUSFS |
| `5.15` | [`config/gki-android13-5.15.env`](config/gki-android13-5.15.env) | Clang `r547379` | `sukisu-nova` + SUSFS + KPM |
| `6.1` | [`config/gki-android14-6.1.env`](config/gki-android14-6.1.env) | Clang `r547379` | `sukisu-nova` + SUSFS + KPM |
| `6.6` | [`config/gki-android15-6.6.env`](config/gki-android15-6.6.env) / [`gki-android15-6.6-lxc-docker.env`](config/gki-android15-6.6-lxc-docker.env) | Clang `r547379` | `sukisu-nova` + SUSFS + KPM (optional BBG / LXC / Docker) |
| `6.12` | [`config/gki-android16-6.12.env`](config/gki-android16-6.12.env) | Clang `r584948c` | `sukisu-nova` + SUSFS + KPM |
| `6.18` | [`config/gki-android17-6.18.env`](config/gki-android17-6.18.env) | Clang `r596125` | `sukisu-nova` + KPM |

### Redmi 8A (olivelite, SDM439, Linux 4.19) profiles

Three ready-to-run profiles target the Xiaomi Redmi 8A (`olivelite`) using
JackA1ltman's SDM439 4.19 kernel source, BakaSU, and the SUSFS v2.4.0 4.19
backport:

| Profile | What it builds |
| --- | --- |
| [`config/olivelite.env`](config/olivelite.env) | BakaSU (`KSU_SUSFS` inline hook) + SUSFS v2.4.0 + inline hooks |
| [`config/olivelite-nomount.env`](config/olivelite-nomount.env) | the above + NoMount v2.4.0 built-in (`CONFIG_NOMOUNT=y`) |
| [`config/olivelite-nomount-bbg.env`](config/olivelite-nomount-bbg.env) | the above + Baseband-guard built-in (`CONFIG_BBG=y`) |

Details:

- **Kernel source:** `JackA1ltman/android_kernel_xiaomi_sdm439-4.19`, branch `ksu-next`, with a merged `vendor/xiaomi/sdm439/olivelite_defconfig` generated from `vendor/msm8937-perf_defconfig` + `vendor/xiaomi-sdm439.config`. It enables `CONFIG_MACH_XIAOMI_OLIVELITE=y`, the Mi439 drivers, and `CONFIG_THREAD_INFO_IN_TASK=y`.
- **KernelSU:** BakaSU pinned commit `963810b7a14406599ced98b8d64107921b01a951`; `CONFIG_KSU_SUSFS=y` selects its **SUSFS Inline Hook** mode, so `KSU_HOOK_MODE=none` (no manual hooks).
- **SUSFS:** v2.4.0 clean combined 4.19 patch (`patches/susfs-olivelite-v2.4/`) plus JackA1ltman's `susfs_inline_hook_patches.sh`; no old v1.5.5 patch from `susfs4ksu` is downloaded.
- **NoMount:** v2.4.0 kernel source vendored in `patches/nomount-v2.4/` (pin commit `950d2ca6193d26fcd460e39397c31758e04d06ae`), applied via `NOMOUNT_PATCH` after SUSFS. On 4.19 it is built-in; the prebuilt NoMount GKI LKMs are only for 5.10+.
- **Baseband-guard:** pinned `BBG_REF=48d9fdea643bcb41d204541400e9d8656b97a54f`; uses BBG's pre-5.1 SELinux compatibility path on this 4.19 tree (including the Redmi 8 `security/selinux/Makefile` quoting fix in `bbg_apply()`). `CONFIG_BBG_BLOCK_BOOT` is left off so boot/recovery/DTBO/userdata remain allowlisted.
- **Toolchain:** AOSP Clang `r450784e` + AOSP GCC 4.9 arm64/arm32 binutils with `LLVM=1 LLVM_IAS=1`, `LD=ld.lld`, `CLANG_TRIPLE=aarch64-linux-gnu-`. The integrated assembler avoids this tree's vdso `-no-integrated-as` failure, and using AOSP Clang avoids proton-clang's old bundled host `ld` failing on modern Ubuntu (`.relr.dyn`).
- **Manager & after-flash:**
  - **BakaSU manager:** use the nightly CI APK built from BakaSU mainline code: <https://nightly.link/Baka-SU/BakaSU/workflows/build-manager/main> (set via `KSU_CUSTOM_MANAGER_URL`). The GitHub release APK is outdated for this mainline-based kernel. BakaSU also supports the official [KernelSU](https://github.com/tiann/KernelSU/releases) and [KOWSU](https://github.com/KOWX712/KernelSU/releases) managers per its [docs](https://github.com/Baka-SU/BakaSU/blob/main/docs/README.md).
  - For NoMount profiles, use the matching NoMount v2.4.0 metamodule/CLI (`nm version` reports version 24).
  - Baseband-guard has no userspace tool. Verify it from a root shell via `dmesg | grep -i baseband_guard` (boot lines plus `marked as untrusted process` after a `su` command) and a harmless protected-block test (`chmod` on `/dev/block/by-name/modem` should log `baseband_guard: deny setattr on protected partition`; never test with real partition writes). See [`maxsteeel/nomount`](https://github.com/maxsteeel/nomount) and [`vc-teahouse/Baseband-guard`](https://github.com/vc-teahouse/Baseband-guard) for upstream details.
- **Flashing:** back up `boot` and `dtbo` first. `NEED_DTBO=false`; the AnyKernel3 zip replaces `Image.gz-dtb` in `boot` and does not touch `dtbo`, `vendor`, `system`, or `/data`. Kernel modules are not packaged.
- **Validation status:** compile-verified on GitHub Actions (latest full release build succeeded); hardware flashing/root/BBG behavior is not automatically tested in CI.

## Quick start

1. Fork this repository.
2. Edit [`config.env`](config.env) — at minimum `KERNEL_SOURCE`, `KERNEL_SOURCE_BRANCH`, `KERNEL_CONFIG` and `KERNEL_IMAGE_NAME`. For a specific device, copy `config.env` to `config/<device>.env` and pass that path as `Config file to build` (for example `config/olivelite-nomount-bbg.env`).
3. Go to `Actions` → `Build Kernel` → `Run workflow`.
4. Pick your KernelSU variant, SUSFS, LXC & Docker, and other options, then run.
   - Want to test patches and `.config` without a 40-minute compile? Set `dry_run` to `true`.
   - **Releases are published by default** (`publish_release` defaults to `true`). The workflow creates a GitHub Release containing the AnyKernel3 zip, kernel image, `SHA256SUMS`, `build-manifest.json`, and `defconfig.diff`. Set `publish_release` to `false` if you only want the build's workflow artifacts.
5. Flash the AnyKernel3 zip from a custom recovery (after backing up `boot`/`dtbo`). If you set `publish_release=false`, download the AnyKernel3 artifact from the workflow run instead.

The dropdowns all default to `config`, meaning "use whatever the config file says". They **override** the matching key in `config.env` only when you actively change them.

See [`examples/matrix-build.yml`](examples/matrix-build.yml) for parallel multi-device / multi-variant builds.

## Supported KernelSU variants

Selected with `KSU_VARIANT`:

| Value | Project | Notes |
| --- | --- | --- |
| `none` | — | No root solution, plain kernel build (can still use `ENABLE_LXC` / `ENABLE_DOCKER`, etc.) |
| `kernelsu` | [tiann/KernelSU](https://github.com/tiann/KernelSU) | The original. **Dropped non-GKI support at v1.0**, so older kernels are pinned to `v0.9.5` automatically |
| `kernelsu-next` | [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) | Branches are `dev` (default), `stable`, `legacy`. Use `legacy` for older kernels |
| `sukisu-nova` | [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) | Formerly SukiSU-Ultra. `main` is the modular v4 tree (supports KPM); `builtin` and `builtin-new` are source-integrated trees that ship SUSFS (`sukisu-ultra` still works as an alias) |
| `resukisu` | [ReSukiSU](https://github.com/ReSukiSU/ReSukiSU) | A re-fork of SukiSU-Nova aimed at legacy/non-GKI kernels, with multi-manager support |
| `rsuntk` | [rsuntk/KernelSU](https://github.com/rsuntk/KernelSU) | Also known as RKSU |
| `custom` | Any fork | Uses `KSU_CUSTOM_REPO`, `KSU_CUSTOM_SETUP_REF`, `KSU_CUSTOM_DIR` (including community mirrors); the olivelite profiles use this with [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) |

`KSU_REF` takes a branch, tag or commit SHA. **Leave it blank** to let the action pick a sensible ref for your kernel version. Refs are validated before invoking `setup.sh`, and the downloaded script's SHA-256 is logged.

`KSU_CUSTOM_MANAGER_URL` overrides the manager link written to build metadata, release notes, and the Manager APK field in releases. The olivelite profiles point it at the BakaSU mainline nightly manager.

## SUSFS

Set `ENABLE_SUSFS=true`. By default, patches come from [susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu); the branch is chosen from your kernel version (`SUSFS_BRANCH=auto`) or can be overridden manually. `SUSFS_DISABLE_LOG=true` disables kernel logging.

Bundled-patch controls for trees that need a newer or rebased patch:

- `SUSFS_BUNDLED_PATCH=true` — skip cloning `susfs4ksu` and copying its `fs/*.c` / `include/linux/*.h`; use the in-repo `SUSFS_KERNEL_PATCH`, which carries both the SUSFS sources and kernel hooks (used by the olivelite v2.4.0 profile).
- `SUSFS_KERNEL_PATCH` — path (relative to repo root or absolute) to a bundled kernel patch; overrides the upstream `50_add_susfs_in_*.patch`.
- `SUSFS_INLINE_HOOK_SCRIPT` — optional shell script run in the kernel tree after the SUSFS kernel patch (used for the v2.4.0 inline hooks).
- `SUSFS_BRANCH` — branch override for the non-bundled path; a bundled profile records branch `bundled` in build metadata.

Boolean/tristate `KSU_SUSFS*` Kconfig options are discovered dynamically from the patched tree (string/int/hex options are skipped automatically).

> **Known rough edge (default upstream path):** susfs4ksu's non-GKI branches have not been updated since early 2025 and still target KernelSU's old flat source layout. For pre-5.10 trees needing SUSFS, `KSU_VARIANT=sukisu-nova` with `KSU_REF=builtin` is the cleanest default choice; the olivelite profiles instead use the bundled SUSFS v2.4.0 4.19 backport with BakaSU.

## LXC & Docker support (independently selectable)

`ENABLE_LXC` and `ENABLE_DOCKER` are **two independent switches** — enable either one on its own, or both together (matching the `lxc` and `docker` workflow inputs):

- **Shared container baseline** (applied when either is enabled):
  - Disables `CONFIG_ANDROID_PARANOID_NETWORK`;
  - Enables Namespaces (`UTS/IPC/USER/PID/NET`), core Cgroups (`CPUACCT/DEVICE/FREEZER/SCHED/PIDS/CPUSETS/MEMCG/BLK_CGROUP`), SysV IPC, POSIX Mqueue, Seccomp, and base Bridge/Veth/NAT networking;
  - Intentionally leaves `CONFIG_RT_GROUP_SCHED` untouched so Android `schedtune` scheduling remains intact;
  - Applies the `cgroup.c` compatibility patch (`ENABLE_CONTAINER_CGROUP_PATCH=true`): patches `cgroup_add_file()` to create subsystem-prefixed symlinks via `kernfs_create_link()` when mounted with `CGRP_ROOT_NOPREFIX`.
- **LXC-specific (`ENABLE_LXC=true`)**: `CONFIG_UNIX98_PTYS`, `CONFIG_CHECKPOINT_RESTORE`, `CONFIG_FUSE_FS`, `CONFIG_NET_CLS_CGROUP`, `CONFIG_CGROUP_NET_PRIO`/`CLASSID`.
- **Docker-specific (`ENABLE_DOCKER=true`)**: `CONFIG_OVERLAY_FS` (`REDIRECT_DIR`/`INDEX`), `CONFIG_BLK_DEV_DM`, `CONFIG_DM_THIN_PROVISIONING`, `CONFIG_BRIDGE_NETFILTER`, `CONFIG_IPVLAN`, `CONFIG_VXLAN`, IPVS / Netfilter (`ADDRTYPE`, `CONNTRACK`, `MASQUERADE`, `NF_TABLES`), `CONFIG_CGROUP_BPF`.
- **Effective `.config` assertion**: verifies right after `make defconfig` that the required symbols for whichever option(s) you enabled survived dependency resolution.
- See [`config/gki-android15-6.6-lxc-docker.env`](config/gki-android15-6.6-lxc-docker.env) for a sample profile.

## Security & extra patches

| Option | Effect |
| --- | --- |
| `ENABLE_BBG` | Integrates [Baseband-guard](https://github.com/vc-teahouse/Baseband-guard) LSM (`CONFIG_BBG=y`), pinned by `BBG_REF`. On 4.19/pre-5.1 trees without `DEFINE_LSM`, applies BBG's SELinux compatibility patches and a `security/selinux/Makefile` quoting fix; on newer trees registers `baseband_guard` in `CONFIG_LSM` defaults. `CONFIG_BBG_BLOCK_BOOT` is left off by default. |
| `NOMOUNT_PATCH` | Applies a vendored NoMount kernel patch after SUSFS (e.g. `patches/nomount-v2.4/0001-add-nomount-v2.4.0.patch` for olivelite); pair with `EXTRA_DEFCONFIG=CONFIG_NOMOUNT=y`. Adds `fs/nomount/` and wires `fs/Makefile` + `fs/Kconfig`; no userspace kernel hooks are needed. |
| `ENABLE_PATH_UMOUNT` | Backports `path_umount()` (plus `fs/internal.h` prototype) for kernels older than 5.9 |
| `ENABLE_HIDE_STUFF` | Extra removal of KernelSU traces |
| `ENABLE_KPM` | SukiSU-Nova's Kernel Patch Module support (`sukisu-nova` + `arm64` only) |
| `KSU_HOOK_MODE` | `auto` (kprobes on 5.10+, manual below) / `kprobes` / `manual` / `tracepoint` / `syscall` / `none` |
| `ENABLE_BBR` / `ENABLE_ZRAM_OPTIMIZE` | Enable TCP BBR congestion control / LZ4 ZRAM presets |
| `CUSTOM_PATCH_DIR` / `CUSTOM_PATCH_URLS` | Apply local (`pre/` and root/`post/`) or remote `.patch` files cleanly |

## Caching, LTO, Dry-Run & Diagnostics

- **Toolchain & ccache**: `ENABLE_TOOLCHAIN_CACHE=true` caches downloaded Clang/GCC toolchains via `actions/cache`; `ENABLE_CCACHE=true` persists ccache in a consistent `CCACHE_DIR` and prints `ccache -s` stats.
- **Granular LTO**: `LTO_MODE` accepts `default`, `thin`, `full`, or `none` (backward-compatible with `DISABLE_LTO=true`).
- **Effective `.config` assertions**: catches dropped `CONFIG_KSU`, `CONFIG_KSU_SUSFS`, `CONFIG_KPM`, `CONFIG_BBG`, `CONFIG_NOMOUNT`, and LXC/Docker options right after `make defconfig`.
- **Dry-run preflight**: `DRY_RUN=true` runs config, clone, KSU, patches, `make defconfig`, and `.config` verification without compiling.
- **Failure diagnostics**: failed CI runs automatically upload `diagnostics-*` (`defconfig.diff`, `effective.config`, and any `*.rej` reject files).

## Toolchains

Verified working AOSP Clang pairs (2026-07):

| `CLANG_BRANCH` | `CLANG_VERSION` |
| --- | --- |
| `main-kernel` | `r596125` (newest) |
| `main-kernel-2026` | `r584948c` |
| `main-kernel-2025` | `r547379` |
| `main-kernel-build-2024` | `r510928` |
| `master-kernel-build-2022` | `r450784e` |
| `master-kernel-build-2021` | `r416183b` |

Use `r416183b` (Clang) or GCC for `3.18`–`4.4`, `r450784e` for `4.9`–`4.19`, and `r547379` or newer for `5.10+`. Custom toolchains (`USE_CUSTOM_CLANG=true`) automatically detect nested `*/bin/clang` directories inside archives.

For the olivelite 4.19 profiles, keep `USE_LLVM=true` (adds `LLVM=1 LLVM_IAS=1`) with AOSP Clang `r450784e` + AOSP GCC 4.9 binutils; this uses Clang's integrated assembler and avoids both the tree's `-no-integrated-as` vdso failure and old host-linker incompatibilities.

## Packaging & Notifications

- **Releases published by default**: `publish_release` (workflow input and `workflow_call` input) defaults to `true`. A successful non-dry-run build creates a GitHub Release tagged `<device>-<ksu-slug>-<timestamp>` with the AnyKernel3 zip, kernel image, `SHA256SUMS`, `build-manifest.json`, and `defconfig.diff`. Workflow artifacts remain available on the run as the transfer step for the release job; set `publish_release=false` to skip the release job.
- **AnyKernel3 (`AK3_MODE=auto|gki|legacy`)**: removes upstream sample scripts and generates a clean `anykernel.sh` with `IS_SLOT_DEVICE=auto` and `split_boot/flash_boot` (GKI 5.10+) or `dump_boot/write_boot` (legacy).
- **`boot.img` repacking (`BOOT_IMG_BACKEND=auto|mkbootimg|magiskboot`)**: accepts URLs or local files; uses `shlex.split` for `mkbootimg` (preserving spaces inside `--cmdline`) or `magiskboot`.
- **Provenance**: `SHA256SUMS`, `build-manifest.json`, `defconfig.diff`, and the variant's Manager link are included in the release/artifacts.
- **Telegram / Discord**: configure repository secrets `TG_BOT_TOKEN` + `TG_CHAT_ID` (optional `TG_THREAD_ID`) or `DISCORD_WEBHOOK_URL` to receive build notifications (Telegram attaches the AnyKernel3 zip automatically when <= 50 MiB).

## Local & Docker builds

```bash
# Run locally (Linux / WSL)
bash scripts/run-local.sh config.env
bash scripts/run-local.sh config/gki-android15-6.6-lxc-docker.env --dry-run

# Or build in the exact Ubuntu 24.04 environment via Docker
docker build -t kernelsu-action .
docker run --rm -v "$PWD:/work" kernelsu-action config/olivelite-nomount-bbg.env
```

## Layout

```
.github/workflows/
  build-kernel.yml   build entry point (workflow_dispatch + workflow_call), Release publishing
  ci.yml             shellcheck / actionlint / unit tests / config validation / upstream link check
examples/
  matrix-build.yml   parallel multi-device / multi-variant matrix example
scripts/
  lib.sh             logging, retry, portable sed, git SHA clone, Kconfig helpers
  config.sh          config resolution, input overrides, validation
  toolchain.sh       clang / gcc / mkbootimg / magiskboot
  source.sh          kernel source checkout
  kernelsu.sh        variant registry (including custom) and installation
  patches.sh         SUSFS (bundled + inline hooks) / NoMount / path_umount / hide_stuff / hooks / BBG / LXC&Docker / custom patches / KPM
  build.sh           defconfig injection, .config verification, compilation
  package.sh         AnyKernel3 / boot.img / build-manifest.json / SHA256SUMS
  notify.sh          Telegram / Discord notifications
  run-local.sh       local & Docker single-command runner
patches/
  legacy_ksu_hooks.sh          sed-based hook script (fallback for manual mode)
  olivelite/pre/               merged olivelite defconfig patch
  olivelite/hooks/             JackA1ltman's SUSFS v2.4.0 inline hook script
  susfs-olivelite-v2.4/        merged clean SUSFS v2.4.0 + Redmi 8 fixed patch
  nomount-v2.4/                vendored NoMount v2.4.0 kernel source + wiring patch
tests/
  run_tests.sh       automated unit test suite
Dockerfile           Ubuntu 24.04 local build image
```

## Credits

This repository builds on and pulls patches/sources from the following projects. Huge thanks to their authors and maintainers:

### Device kernel and patch sources used by the olivelite profiles

- [JackA1ltman/NonGKI_Kernel_Build_2nd](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) — Redmi 8/8A 4.19 builder workflow, the SUSFS v2.4.0 `susfs_patch_to_4.19.patch`, the `susfs_inline_hook_patches.sh` inline hook script (copyright simonpunk / backslashxx, shell authoring JackA1ltman), and the Redmi 8 BBG `security/selinux/Makefile` compatibility workaround.
- [JackA1ltman/NonGKI_Kernel_Patches](https://github.com/JackA1ltman/NonGKI_Kernel_Patches) (`mi_kernel`) — `redmi_8_419/susfs_fixed.patch`, merged into the clean olivelite SUSFS v2.4.0 patch.
- [JackA1ltman/android_kernel_xiaomi_sdm439-4.19](https://github.com/JackA1ltman/android_kernel_xiaomi_sdm439-4.19) — branch `ksu-next`, the SDM439 Linux 4.19 kernel source used by the olivelite profiles.
- [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) — SUSFS original project and kernel hooks; `backslashxx` for inline hook contributions credited in the hook script. The olivelite v2.4.0 patch is a community 4.19 backport derived from this line of work.
- [maxsteeel/nomount](https://github.com/maxsteeel/nomount) — NoMount v2.4.0 kernel source (`kernel/src/*`, GPL-2.0) vendored in `patches/nomount-v2.4/`.
- [vc-teahouse/Baseband-guard](https://github.com/vc-teahouse/Baseband-guard) — Baseband-guard LSM, `setup.sh`, `sepatch.txt`, and kernel sources fetched at build time (GPL-2.0).
- [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) — BakaSU KernelSU fork (`custom` kernel tree) used by the olivelite profiles; supports official KernelSU/KOWSU managers and SUSFS Inline Hook mode.

### Upstream tools, forks, and patch collections

- [AnyKernel3](https://github.com/osm0sis/AnyKernel3)
- [AOSP](https://android.googlesource.com) (AOSP Clang and GCC prebuilts)
- [KernelSU](https://github.com/tiann/KernelSU)
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)
- [ReSukiSU](https://github.com/ReSukiSU/ReSukiSU)
- [rsuntk/KernelSU](https://github.com/rsuntk/KernelSU)
- [susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu)
- [Baseband-guard](https://github.com/vc-teahouse/Baseband-guard)
- [SukiSU_patch](https://github.com/SukiSU-Nova/SukiSU_patch)
- [xiaoxindada](https://github.com/xiaoxindada)

License note: vendored/derived patches and sources retain their upstream licenses and copyright notices (NoMount kernel files and Baseband-guard are GPL-2.0; SUSFS-derived work follows its upstream license; KernelSU/KernelSU forks are GPL-2.0; AnyKernel3 is GPL-2.0).
