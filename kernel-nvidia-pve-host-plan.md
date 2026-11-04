# KERNEL + NVIDIA PVE-host migration plan (xanmod multi-arch CI + host driver)

Status: the plan was validated and the kernel-pve lane is now built and
published in THIS repository (owner GO 03/11; the split R-804 moved the lane
here from DaemonCores-VE — see the "post-split lane record" below). The
remaining host/GPU/VM paths stay PENDING, GO-gated.

## 0. Verification — is the kernel the CI/debian-bootc blocker?

Answer: **NO, verified from source.**

- `debian-bootc` carries its own kernel pipeline independent of the images:
 kernel.org tarball + CachyOS BORE patch (`kernel/patches.yml`, stage
 `common`), rolling `track:` that only moves a version forward when every
 patch source provides its file, patch_guard on the pristine tree, and the
 last-good published deb is kept on any failure
 (`docs/kernel-patches.md` — a page of the **debian-bootc** wiki, sibling clone
 `../debian-bootc.wiki`;
 `docs/gotchas/kernel-series-without-bore-patch.md` in the same wiki).
- One real gotcha exists (CachyOS 7.3 series has only `bore-cachy`, so the
 tracker stays on 7.2.x), but it is a deliberate *pin by the tracker*, not a
 CI blockage.
- `DaemonCores-VE` images install `proxmox-default-kernel` (stock Debian
 package) and prune `/usr/lib/modules` — the VE pipeline never builds a
 kernel (`docs/ci-catchup-plan.md` Écart 5 is about the Containerfile arm64
 matrix, not the kernel).

Consequence (branch chosen per directive): the kernel is NOT the blocker, so
the host-side kernel work goes **proxmox kernel source + XanMod patches**, at
the granularity of a dedicated CI job — not a merger with the debian-bootc
kernel lane (XanMod is monolithic there and collides with BORE; the two
pipelines stay separate).

## 1. Facts harvested (read-only, 2026-10-30)

| Fact | Value | Source |
|------|-------|--------|
| the docker VM kernel | `7.3.0-x64v3-xanmod1` (Debian 13, `/boot` carries only this kernel) | `uname -r`, `ls /boot` |
| GPU in the docker VM | RTX GPU Rev. A (TU102, all 4 PCI functions) in passthrough | `lspci` on the VM |
| NVIDIA driver in the VM | **none at the OS level**: no nvidia packages in dpkg, no `/proc/driver/nvidia`, no `/dev/nvidia*` | dpkg/lspci probes |
| PVE host the test host | Debian 13 base, `proxmox-kernel-7.0.14-14-pve-signed` + `proxmox-kernel-7.0.2-6` installed, `proxmox-kernel-helper 1:9.2.0+bootc1`, PVE 9.2 suite; **running kernel = `6.12.107+deb13-amd64` (Debian's)**, `pveproxy`/`pve-cluster` INACTIVE, `/etc/pve` absent, `qm`/`pct` not in `/usr/sbin` | dpkg + probes |
| XanMod 7.3 upstream | `gitlab.com/xanmod/linux-patches`, directory `linux-7.3.y-xanmod` with per-topic subdirs (`xanmod` 18 numbered patches, `clearlinux`, `mm`, `net`, `binder`, `userns`, `zen`, `kconfig`, `pci_acso`, `valve`) | GitLab tree API, checked live |

**Anomalies to flag to the project (outside this lane's scope but load-bearing):**
1. The PVE host currently boots Debian's own 6.12 kernel, not the installed
 `proxmox-kernel-7.0.14-14-pve`; `pveproxy` and `pve-cluster` are inactive
 and `/etc/pve` (pmxcfs) is not mounted. Either the host is mid-rewrap to the
 bootc image (a `+bootc1` helper suffix exists) or the PVE daemons were
 decommissioned during a migration step that is not recorded in the state
 master. Every qemu/passthrough manipulation below assumes this is resolved
 and visible again (`/etc/pve`, `qm list`, `qm config 100`).
2. **No NVIDIA driver is installed in the docker VM** despite the passthrough.
 The "driver nvidia" to expatriate may therefore live in a container image
 or another VM, not in the VM OS. Confirm with the project which artefact
 actually serves the GPU before any host-side packaging.
3. The docker VM's xanmod kernel has no dpkg provenance for `/boot` files
 (dpkg -S returns nothing readable) — likely installed outside dpkg or the
 kernel .deb name differs; do not rely on reconstructing it from the VM.

## 2. Design — kernel PVE + XanMod, multi-arch CI job (build only, no host impact)

Layout (follows the debian-bootc kernel conventions, ported, not reinvented):

```
DaemonCores-VE/workflows/bootc-debs-builder/kernel-pve/
 patches.yml — the file copy of the canonical patches schema (the
 LIVE definition for the pve mode moved into the
 native `patches:` key of the kernel-pve entry in
 packages.yml, 2026-10-29)
 kconfig/gpu/*.cfg — transverse vendor GPU config sets (merged in one build)
 kconfig/x86-common.cfg + x64v{1,2,3}.cfg — flavour fragments (LOCALVERSION)
DaemonCores-CI/scripts/kernel_helpers.sh — the STANDARD kernel build
 primitives for BOTH modes (sourced implicitly by deb_helpers.sh):
 kernel_fetch_source / kernel_apply_patches (patches.yml file OR the
 native PATCHES_JSON entry export) / kernel_merge_config /
 kernel_build_debs / kernel_pve_prepare; guard: sha256 patch lock when the
 manifest carries one (debian-bootc), all-or-nothing dry-run otherwise.
DaemonCores-VE/workflows/bootc-debs-builder/packages.yml, kernel-pve entry —
 THE production path (2026-10-29): class entry, one variant per microarch
 (KERNEL_ARCH_LEVEL x64v1/v2/v3; arm64 coded, disabled via the kernel-arm
 flag of manifest-expand), debs published to the DaemonCores APT repo like
 every other package; installable in the bootc images from that repo; no
 deps (wave 0); no +bootc1 suffix — the flavour IS the version suffix.
```

**Strategy (lead, 30/10 — supersedes any finer-grained variant matrix):**
NO rebuild per fine architecture. debian-bootc stays without
rebuild-per-arch (transverse modules). On the PVE side the kernel variants
are TRANSVERSE: 2-3 packages built from the SAME source and config —
- `x64v1` (default), `x64v3` (the reference machine), and optionally `x64v2`;
- the variant is chosen AT FIRST BOOT by x86-64-v3 detection, not at
 package install time;
- ARM = ONE cross-compiled build in the same job, no microarch matrix;
- backport to debian-bootc afterwards (same helper/patches, transverse
 variant packages; low porting cost).

Build recipe per variant (2026-10-29: the recipe IS the packages.yml
kernel-pve entry, orchestrating the standard CI kernel helper — the
"outside of the deb pipeline" choice of the first draft is superseded):

1. Base: `debian:trixie` + Proxmox no-subscription repo → `apt-get source`
 the installed `proxmox-kernel-7.0` packaging (no invented upstream URL, the
 version tracks whatever the host runs).
2. Extract the packaging's kernel tree, merge the host `.config` seed
 (captured from the host during the non-risky window) + XanMod kconfig
 fragment (`linux-7.3.y-xanmod/kconfig`).
3. Apply XanMod patch set in topic order (xanmod, then clearlinux), guard +
 dry-run first, drift = hard fail. ONE tree prepared; every x86 variant is
 then a config-fragment + repackage pass over the SAME tree (no N full
 kernel builds).
4. `make bindeb-pkg` → deb published as workflow artifact per flavour;
 debs are NEVER auto-installed on the host. All debs install side by side
 (distinct pack names `linux-pve-xanmod-{flavour}`); GRUB picks per boot.
5. Flavours built (from one tree/job, in order):

| Flavour | arch | Microarch flags | Notes |
|---------|------|-----------------|-------|
| x64v1 | amd64 | baseline | default |
| x64v3 | amd64 | x86-64-v3 | flavour of the current VM kernel, the reference machine |
| x64v2 | amd64 | x86-64-v2 | OPTIONAL — built only on request |
| arm64 | arm64 | defconfig | single build, cross-compiled in the same job |

6. First-boot variant choice: a bootc/karg or an initramfs probe checking
 `grep x86-64-v3 /proc/cpuinfo` (or CPUID leaf) that selects the
 `linux-pve-xanmod-x64v3` entry over the `x64v1` default; the default stays
 x64v1 when detection is inconclusive. The exact mechanism (grub default
 entry vs. bootc kernel args vs. a system generator) is decided at GO with
 the image lane.

Non-goals for this lane: LTS/rebase tracking automation (the PVE kernel
version is the anchor), secure-boot signing (unsigned debs, host boots a
manual kernel), and integration into the deb pipeline cache/waves.

## 3. Design — NVIDIA driver, host side (passthrough → host-driver, GO-gated)

The intent: after the passthrough is cut, the PVE host (bootc) owns the GPU
and serves LXC guests (portail-runner-gpu 122) via host driver + device
files + library bind mounts, following the standard Proxmox NVIDIA LXC
pattern.

Steps, each with its own gate:

1. **N-PENDING (coordination)**: cut the passthrough of the docker VM. Only
 possible when no CI/gpu-lane is running and with a GO. Capture the
 VM's GPU config (`qm config <vmid> | grep hostpci`) BEFORE — blocked by
 anomaly 1 above (host PVE stack not visible).
2. **N-PENDING**: on the host, ensure the PVE host image boots a kernel that
 NVIDIA can build against (the PVE+xanmod deb from §2, flavour x64v3 to
 match the VM's proven setup, or the stock `proxmox-kernel` — pick at GO).
3. **N-PENDING**: install the NVIDIA driver in the host image: `dkms` build of
 the NVIDIA module against `/lib/modules/<pve kernel>/build`, or the
 `nvidia-driver` Debian package with `dkms` (Debian packaging is
 trixie-compatible). On the bootc host this lands in the image build, not a
 host-local apt run — a new deb overlay package (mirror rule of the house)
 or an extra `dnf/bootc` layer, decided at GO with the image lane.
4. **N-PENDING**: LXC sharing config for CT 122 (`/dev/nvidia*` device
 passthrough + `libnvidia-container`-style lib bind mounts), in the
 state master.
5. Validation: `nvidia-smi` on the host AND inside CT 122 with a CUDA job;
 VM the docker VM must stay untouched (read-only invariant) — the
 passthrough removal is the ONLY write that touches the GPU chain.

## 4. File of operations (ordered)

- [x] K-01 blocker verification (§0) — done, source-based.
- [x] K-02 facts harvest (§1) — read-only probes done.
- [x] K-03 non-risky drafting (this commit): patches.yml manifest, lib
 scripts, reusable CI workflow + thin caller, plan doc — NOT RUN; the
 kernel build itself waits for the GO on this plan.
- [x] K-03b (2026-10-29): production wiring — kernel-pve entry in
 packages.yml (class-variants, native `patches:` data, standard CI
 kernel helper), dedicated workflows deprecated (cron removed).
 Validation: manifest-expand simulation, bash -n of every expanded
 pytest (75 passed on 69 test functions, parametrized, incl.
 tests/test_kernel_helpers.py). No
 real kernel build in this lane — the in-flight kernel lane owns it.
- [ ] K-04 PENDING: GO on this plan (incl. the transverse-variant
 strategy §2), then resolve host anomaly 1 (PVE stack visibility),
 then first CI run of the kernel-pve workflow (build only, artifact).
- [ ] K-06 PENDING GO: host bootc kexec/reboot on the new kernel (§3 step 2)
 — irreversible reboot, coordinate with the proxy-cutover window
 (watchdog in force).
- [ ] K-07 PENDING GO (with GPU-idle window): cut passthrough (§3 step 1),
 then driver install and CT-122 sharing.
- [ ] K-08 backport to debian-bootc: same helper/patch lib, transverse
 variant packages (low porting cost) — after the PVE lane validates.
- [ ] K-09 state master updated.
## Post-split lane record (moved from the DaemonCores-VE wiki — R-804, the lane builds here)

### 2026-11-04 — arm64 v3d build breakage turned off

- Run 41744189386 (a9b3480 relaunch): the amd64 lane fully green (4
  linux-image debs x64v1..v4-xanmod1, publish success) but the three arm64
  kernel-pve jobs (armv8.0, armv8.2-lse, armv9-sve2) failed identically:
  `drivers/gpu/drm/v3d/v3d_submit.c:277-286` in the proxmox pve-kernel
  ubuntu-kernel 7.0.14 submodule references `v3d_pm_runtime_get` /
  `v3d_stats_get` implicitly and struct `v3d_job` without `has_pm_ref` /
  `client_stats` / `global_stats` — the sibling v3d objects compile, only
  `v3d_submit.o` breaks (the tree's v3d driver is in an inconsistent state;
  no shared patch touches drivers/gpu/drm/v3d).
- Fix `9b29c21`: the lane sur-ride file (`kernel-pve/kconfig/sur-rides.cfg`)
  carries `# CONFIG_DRM_V3D is not set` — GPU doctrine: the PVE kernel debs
  never compile GPU drivers, GPU comes from the debian-bootc APT repo.

### 2026-11-03 16:4x — rolling anchor cut fix

- The kernel-pve rolling-version resolution used `cut -d' - '` on the
  `apt-cache search` output — GNU cut rejects the multi-character
  delimiter, so every x64v1..v4 build fell back to a reused .deb (and the
  run went red). Fixed by taking the first whitespace field instead
  (`awk`), same sed/sort pipeline. Commit `70d3f4c`+fix; evidence: run
  41636046265 job kernel-pve-x64v4 `cut: the delimiter must be a single
  character` at the anchor resolution step.

### 2026-11-03 14:05 — the lane consumes the engine export

- `654c8fb`: the shared set arrives from the DaemonCores-CI
  build-deb/kernel-shared checkout (CI_KERNEL_SHARED) — no DC_DATA_REF, no
  dc_data_fetch, no raw dist fetch. Rolling PVE anchor (newest
  proxmox-kernel-<kernel>-pve of the repo); series resolved by the REAL
  kernel version on the packaged tree; kernel-pve/kconfig/ restored
  lane-local. CI side: DaemonCores-CI `128d4d0`, debian-bootc `35f4d6d`
  (no carbon copy on the bootc lane either).

### 2026-10-30 — first real build (artifacts-only, no install/reboot)

- Podman container on the PVE host, debs in a scratch dir (never the
  repos), cpuset 8-15 (CPU only), dedicated podman store. The run surfaced
  five real defects, all fixed and pushed: the shared `kernel_pve_prepare`
  dropped the git linkage `make deb-pkg` requires and never committed the
  patch set; the version resolution grabbed `Installed: (none)` instead of
  Candidate; the kconfig fragments lacked trailing newlines; the native
  patch set had diverged from the reviewed list; and the entry's build deps
  omitted `debhelper libdw-dev` and later `gawk`.
- The `make deb-pkg` SOURCE package path is structurally broken for the PVE
  mode (mkdebian regenerates `debian/` after the pre-build commit and
  dpkg-source refuses its own diff): the entry builds with `bindeb-pkg`
  (same binary deb set) — `deb-pkg` source package remains an open item if
  a linux-source deb is ever needed.
- Lanes also retired the invalid `\{` string escape in jq/`yq` filters
  (real jq + the Debian yq both reject it), fixed in the CI's
  `kernel_helpers.sh` and `expand.jq`.

### 2026-11-01 — packaging fallback and DEB_ARCH

- Patch `0014-mm-vmscan-swappiness` needs `fuzz: 2` on the pinned tree
  (dry-run of all 20 manifest patches: only this one needs fuzz).
- `KERNEL_DATA_DIR` was never set in the kernel-pve build (`unbound
  variable`); it is now derived from the repo root with an existence guard.
- objtool `klp-checksum.c` of the pinned Ubuntu tree does not compile when
  libxxhash headers exist; the build passes `ARCH_HAS_KLP=n` (via the CI
  `KERNEL_MAKE_ARGS`) unless the merged config sets `CONFIG_KLP_BUILD=y`.
- The packaging clone now walks back to the newest pve-kernel commit whose
  submodule pins are fetchable; `DEB_ARCH` is derived from `KERNEL_ARCH`
  (was previously unset).
- Silent abort when resolving the kernel version: `apt-cache` takes a
  SIGPIPE inside an `awk ... exit` pipeline under `-e -o pipefail` and
  aborts the assignment silently; the awk now reads the whole input
  (`!s` guard) and `KERNEL_VERSION=7.0.14-26` resolves.
- `proxmox-kernel-helper`: arm64 index stops at 9.2.0 while amd64 has
  9.2.1 — the six deletion-only patches are now empty `<path>.delete`
  markers, applied to both 9.2.0 and 9.2.1 (rc=0 each).

### THP arbitration trail (2026-11-02 → 11-03, closed)

- 11-02: `reboot_timeout: 300` added to the boot tests (estimate, template
  default, to be calibrated on a real run).
- 11-03 12:30: patch-parity reference mode — the lane consumed the shared
  `kernel/patches-shared.yml` + `kernel/kconfig-shared/*` by PINNED commit
  (`DC_DATA_REF`) + sha256 checks; local kconfig copies deleted.
- 11-03 12:55 (owner re-arbitration, superseded above): the shared kernel
  set moves to the BUILD ENGINE — DaemonCores-CI build-deb/kernel-shared,
  exported as `CI_KERNEL_SHARED`; NO dist fetch of a sibling production
  repo anymore; rolling PVE anchor (no pin); lane-local sur-rides restored.
- 11-03 13:05 (definitive, supersedes the THP rows above): THP default =
  ALWAYS on both lanes; the never profile is a DERIVED IMAGE choice with
  thin twins per flavour; the kernel lane sur-ride tree becomes OPTIONAL.
  Post-split (R-804) the final shape is: the VANILLA images bake
  `transparent_hugepage=never` (one compiled kernel, produced here once)
  and the fork ships thin `-thpalways` twins that remove the karg.
