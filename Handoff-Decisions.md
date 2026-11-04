# Handoff — decisions

- **The kernel-pve lib and its deprecated workflow are removed (2026-10-31, owner decision ).**
 The lib copied the shared kernel helpers (`kernel_pve_prepare`,
 `kernel_apply_patches`); the deb lane (`packages.yml`, kernel-pve entry)
 already uses DaemonCores-CI `scripts/kernel_helpers.sh`, so one build path
 remains. The only uncommitted lib change worth keeping (zstd, xz-utils and
 lz4 build dependencies) moved into the entry's apt install list.

- **Deploy rewritten (way (c)) rather than a legacy ostree binary.**
 `ostree container image deploy` no longer exists (builtins moved to
 bootc, then removed from the ostree CLI; `bootc install to-filesystem`
 targets a disk, not a stateroot). pvect-ostree now assembles the
 deployment by hand (commit → deployment_write → composefs) instead of
 pinning an ostree 2024.x --with-rs-ext build.
- **Deduplication via manifest variants only.** One entry per package
 class with `variant-env`/`variant-source`/`deb-glob`; the CI resolver
 expands it. A helper script dedup is refused by design — the mechanism
 is the dedup.
- **Helpers imported implicitly.** `build-deb.sh` sources the shared
 helpers inside the build shell under `set -euo pipefail`; build blocks
 hold pure calls and data. No second copy of a helper in another repo.
- **Overlay patches live at the mirrored path** of the file they patch,
 with the sha256 lock at the package root (`patch_guard.py`); all
 patches dry-run first, drift means skip + last-good. `.patch` files and
 locks are never shipped in the deb.
- **Kernel variants are transverse OCI images, not first-boot choices.**
 The kernel is part of the OCI commit; three images (x64v1 default,
 x64v2 for older Xeons, x64v3 for the reference machine) share one
 tree/config/patchset and the bootc-installer selects at install time;
 ARM is coded in the job but disabled (no need today). A Debian bootc
 backport follows the same installer-selection model later.
- **XanMod over the PVE kernel, BORE kept out of the Debian pipeline.**
 Verified first that debian-bootc has its own autonomous kernel pipeline
 (kernel.org + BORE, patch_guard, XanMod rejected there — collision), so
 the PVE kernel is patched in a separate lane.
- **Guest-type variant A is a true third guest type** (VMTYPE_BOOTC in
 pmxcfs + API + JS section), not a CT filter; the invasive patch is
 assumed, implemented by copying the LXC support surface, and gated by
 `DC_VARIANT_A_GO=1`.
- **ZFS pools mount under `/mnt/<pool>`** (libpve-storage-perl is the
 owner of `zpool create` since PVE 9.x — patching pve-manager for this
 was proven useless); production rollout only after full validation and
 a re-GO.
- **Watchtower removed from every compose** (auto-updates handled by the
 compose2bootc timer) and **dind removed** (nested podman instead).
## Standing trade-offs (from the former `docs/justifications.md`)

- **Proxmox as a bootc image.** The host is assembled in CI and deployed as a
 versioned image: transactional, rollback-oriented, but conventional
 host-side `apt` customization is not the source of truth — persistent
 changes belong in a Containerfile, a package or a documented mutable
 path. Best when hosts converge on a reviewed image.
- **Replacing the Debian kernel.** `proxmox-default-kernel` installs and the
 Debian kernel packages go away; Proxmox features (ZFS, virtio stack) are
 expected to track that kernel. The build aborts when core packages are
 missing and the runtime test boots the image rather than accepting an
 image-only build.
- **Targeted package repacks.** Each repack stays narrow, carries a `+bootc`
 version suffix and has a runtime or file-level test; broad source forks
 would make update review and patch-drift detection harder.
- **Template Toolkit zero-mtime handling.** OSTree deployments can expose
 `/usr` files with an epoch mtime; Template Toolkit treats a falsey mtime
 as an absent template and the Proxmox web interface breaks. The
 `libtemplate-perl` repack maps an existing zero mtime to a non-zero
 sentinel while preserving the missing-file case.
- **ZFS pool mountpoints under `/mnt`** (see the bullet above): guarded by
 anchor checks with a `+dcve` version suffix so an upstream upgrade cannot
 silently drop the behaviour; pools created before the patch are unaffected.
- **Subscription-status patch.** The `pve-manager` repack changes the
 no-subscription response of the web interface — a local product choice,
 isolated and easy to revert, not an Enterprise subscription substitute.
- **Network configuration through service drop-ins.** First-boot network
 generation and hostname reconciliation run as `networking.service`
 pre/post-start hooks so they run when their inputs and outputs matter;
 the trade-off is tighter coupling to ifupdown2 and the unit ordering.
- **Persisting pmxcfs on ZFS.** Opt-in (`dc-config-zfs`): an incorrect
 dataset or import order could keep the configuration filesystem from
 starting; the service must complete before `pve-cluster`, and relocated
 databases are not a backup strategy.
- **Seeding firewall state after pmxcfs.** Files cannot be baked into
 `/etc/pve` (runtime FUSE mount); `dc-firewall-seed` stores templates under
 `/usr/share` and copies them once pmxcfs is available — initial policy
 only, not a per-boot overwrite.
- **Adaptive zram, fan and power services.** Hardware control calibrates
 against the running machine; it must reject implausible sensors and
 unsupported write interfaces, and physical qualification is required
 before enabling write control on a new platform.
- **Immutable Proxmox containers.** `pvect-ostree` keeps the image root
 immutable with writable `/etc` and `/var` state; `compose2bootc` builds
 Podman Quadlet services instead of exposing a Docker socket — custom
 storage/lifecycle code that must be re-tested on Proxmox and OSTree
 upgrades.
- **Keyless image signing.** cosign with GitHub Actions OIDC; no long-lived
 private key. The verification policy must match the expected repository
 and reusable-workflow identity.
- **Privileged installer jobs.** Installer generation and installation need
 mounts, loops and partitioning; never run untrusted pull-request code in
 that permission context and never expose release or package credentials.
- **Shared workflows at `@main`.** The product consumes DaemonCores-CI from
 its main branch (active development stays synchronized); versioned tags
 or commit pins are the next step once the shared interface is declared
 stable.

### Recovered trade-off notes (from the pre-wiki docs/justifications.md)
- The approach is most valuable when hosts are expected to converge on a reviewed image. It is less suitable when every host is intentionally modified by hand.
- Several upstream packages are repacked because their default behaviour assumes a mutable Debian installation rather than an OSTree deployment.
- The repacked `pve-manager` changes the no-subscription response used by the web interface. This is a local product choice, not an Enterprise subscription and not a substitute for vendor support or repository access.
- The change should stay isolated and easy to revert. Users with a Proxmox subscription should evaluate removing the patch and enabling the appropriate vendor repository.
- The seed is intended for initial policy. Ongoing cluster policy remains Proxmox-managed state and should not be overwritten blindly on every boot.
- The hardware-control packages calibrate against the running machine rather than shipping one universal threshold. This can adapt better across dissimilar hosts, but it creates a responsibility to reject implausible sensors, unsupported write interfaces, and unsafe configuration.
- This preserves the versioned-image model inside workloads. It also introduces custom storage and lifecycle code that must be tested during Proxmox and OSTree upgrades.
- The image workflow uses cosign with GitHub Actions OIDC. The current pipeline does not require a long-lived cosign private key or password.
- Installer generation and image installation require mounts, loop devices, partitioning, and access to block-device tooling. Those jobs run with elevated privileges.
- Do not execute untrusted pull-request code in the same permission context, and do not expose release or package credentials to such runs.

## Kernel patch guard: strict dry-run instead of a hash lock (2026-11-01)

`kernel_apply_patches` (DaemonCores-CI `8dec319`) now runs `patch --fuzz=0` and no longer reads a `patches.lock.json`; the kernel-pve entry bumps `HELPERS_VER` to 7. Why: a fuzz-tolerant apply can put a hunk in the wrong place after an upstream change, which the strict dry-run refuses. The effect on the XanMod patches of the kernel-pve entry is not proven yet; `KERNEL_PATCH_FUZZ` is the documented override if a real run needs tolerance.
- 2026-11-02 : `reboot_timeout: 300` added to `workflows/tests.yml` so the shared manifest check passes; the value is an estimate copied from the template default, not measured on this image, to be calibrated from a real run.
- 2026-11-02 : VE stays on its own `Containerfile.base` for now; migrating to the template base is not started until arbitrated.
- 2026-11-02 : the VE image failure at `rm -f /tmp/*` came from the published `pve-manager` deb, which carried a stray `tmp/overlays.*` tree produced by an old `deb_overlay_apply`; the fixed helper never reached the deb because the package content hash ignored the shared scripts. Fix lives in DaemonCores-CI (`9a2b788`: helper scripts folded into the hash); all debs rebuild once. Why not change the Containerfile `rm`: the defect is in the package, removing the cleanup would hide it.
- 2026-11-02 : stack/template endpoints moved from `nodes/{node}/bootc/…` to `nodes/{node}/bootc-stacks/…` because PVE RESTHandler forbids regex and fixed path items at one level (libpve-common-perl `RESTHandler.pm:305,313`); alternative of changing the guest path to a fixed prefix rejected as it breaks the guest URL scheme.
- 2026-11-03 : THP arbitration (owner) — the PVE lane is ALWAYS `never` in the kernel config (`kernel_merge_config` merges the lane-local `/tmp/pve-thp-never.cfg` LAST, ahead of every shared fragment: the hugepage decision belongs to the GUEST via PVE memory: hugepages 2M/1G per VM/CT; host THP=always double-counts memory around guests that manage their own and breaks the balloon); the full-LXC profile is a thin `-thpalways` twin image (`Containerfile.thpalways`, per-arch tag `latest_<arch>-thpalways`, manifest `latest-thpalways`): ONE layer on the SAME kernel/debs (no second kernel build) that sets THP=always at boot via a systemd-tmpfiles `w!` rule; both images are boot-tested on the same sysfs probe asserted against `/usr/share/dc-ve-thp-profile` (default `[never]`, twin `[always]`).
- 2026-11-03 13:05 (definitive arbitration, supersedes the THP rows of 12:14/12:55 above) : THP default = ALWAYS on BOTH lanes (the full-LXC AI profile primes; the shared kconfig ALWAYS pin wins everywhere). The THP=never profile is a DERIVED IMAGE choice: SEVEN thin twins, one per kernel flavour (x64v1..v4 amd64, armv8.0/armv8.2-lse/armv9-sve2 arm64) — each carries the bootc kargs.d karg `transparent_hugepage=never` + a systemd-tmpfiles `w!` rule + the `/usr/share/dc-ve-thp-profile` marker; boot proof asserts [always] default / [never] twins. The kernel-pve lane sur-ride tree becomes OPTIONAL (`sur-rides.cfg` documentation-only). Same arbitration: 7 kernel flavours declared in BOTH packages.yaml (VE arm64 stays coded-disabled, KERNEL_ARM gate; `exclude-series` series-gates bore off the 7.0 packaging tree), and production packages.yaml carry NO native `patches:` list (the rocknix-btrtl module carrier lives in the engine's shared manifest; `require-patches: engine` probes the series of the shared set at version resolution).
- 2026-11-03 12:55 (supersedes the 12:30 reference-mode decision above, owner re-arbitration) : the shared kernel set (patches-shared.yml + kconfig fragments incl. GPU) moves to the BUILD ENGINE — DaemonCores-CI build-deb/kernel-shared, exported as CI_KERNEL_SHARED; NO dist fetch of a sibling production repo anymore (DC_DATA_REF / dc_data_fetch / per-file sha pins retired, `654c8fb`). Rolling PVE anchor: newest proxmox-kernel-<kernel>-pve resolved from the repo at build (no package-name/version pin); the patch SERIES resolves by the REAL kernel version read on the packaged tree's Makefile (echoed in the build log). Lane-local sur-rides tree restored: kernel-pve/kconfig/ (thp-never.cfg merged LAST; hugepages belong to the guests; the -thpalways twin keeps its own profile in the image lane).
- 2026-11-03 : patch parity reference mode — the kernel-pve build consumes the shared `kernel/patches-shared.yml` + `kernel/kconfig-shared/*` of debian-bootc by PINNED commit (`DC_DATA_REF`) + sha256 checks at build time; the local kconfig copies are DELETED (`8d736f9`), the repo key is the sha-pinned trixie archive keyring baked into the buildenv, verified at use (`284` of packages.yml).
