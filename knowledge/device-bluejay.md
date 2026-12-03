# Device: bluejay (Google Pixel 6a, Google Tensor gs101)

Google Pixel 6a (`bluejay`), Tensor gs101, GKI Tier A; on the Android 12 vendor a 5.10 kit reached the LuneOS UI (Dec 2026), on Android 16 the UI is open.

The first Tensor port in the Halium family (no Halium, UT, Droidian or SFOS port of any Tensor device has shipped). Our own ACK-built kernel and the LuneOS initramfs go in `boot`; everything vendor-side stays stock. It is the working reference for one kernel per KMI: the same kernel binary serves panther (device-panther.md). Boot-image tooling and the original hand build: github.com/Herrie82/luneos-bootimg-bluejay.

## Status (as of 30 Sep 2026)

| Area | State | Notes |
|---|---|---|
| Kernel boot | works (hardware) | two panics diagnosed and fixed: module order (MCT clock panic) and FMP module params (boot-images.md § Init patch history) |
| Initramfs, rootfs mount | works (hardware) | |
| Vendor modules | 203/203 load-compatible (host-side) | CRC check and `MODULE_SIG_PROTECT` off; on-device confirmation pending |
| Display / UI | open | HIDL composer path is the proven one; Mali-G78 under libhybris is unproven |
| Wi-Fi, BT | untested since the `MODULE_SIG_PROTECT` fix | the earlier kit never loaded the Wi-Fi/BT modules; BT HAL is AIDL-only |
| Modem, audio, GNSS, camera | untested | HAL surfaces are ones the stack covers (below) |
| Sensors | untested | AIDL multihal v3 |

## Platform facts

Read from factory image `bluejay-bp4a.251205.006` (Android 16 QPR2).

| Fact | Value |
|---|---|
| SoC / GPU | Google Tensor gs101 / Mali-G78 (big-Valhall) |
| Launch layout | A12-launch: no `init_boot`; `boot` (67 MB partition), `vendor_boot` (67 MB), `dtbo`, `vendor_dlkm`, real `super` |
| Stock kernel | `6.1.145-android14-11-gc1de4747ac59-ab14219743`, LZ4 Image, clang 17.0.2 → KMI `android14-6.1`; `CONFIG_MODVERSIONS=y`, `MODULE_SIG_FORCE` not set |
| Console | `ttySAC0` (vendor cmdline); no serial console reachable on the phone |
| Vendor API | `ro.board.api_level=202504`, no `ro.vndk.version` |
| Userdata | ~110 GB partition |

## Kernel

Tier A, built per KMI (kernel-build.md § Tier A). The shipped kernel is ACK tag
`android14-6.1-2026-06_r7` (6.1.172) + `luneos_defconfig`.

- **Yocto**: `meta-android/recipes-kernel/linux-halium-gki/linux-halium-gki_6.1.bb`,
  plain kbuild with Google's prebuilt clang 17 r487747c (kernel-build.md § Step 4).
  `bluejay.conf` sets `GKI_BOOTIMG = "1"` and `PREFERRED_VERSION_linux-halium-gki = "6.1%"`.
- **Kleaf**: `repo init -u https://android.googlesource.com/kernel/manifest -b
  android-gs-bluejay-6.1-android16` = `kernel/common` @ android14-6.1 (path `aosp/`) +
  ~50 `private/google-modules/*` repos + Kleaf tooling, about 10 GB. Stock validation build
  `./build_bluejay.sh --config=use_source_tree_aosp` (~7 min on 64 cores; dist has boot.img,
  dtbo, vendor_dlkm.img, all modules). The kernel-only target is the one in
  kernel-build.md § Step 4; a kernel-only rebuild takes ~5 min, which is what the poison
  bisect ran on. The same tree carries `private/devices/google/{gs201,pantah}` and
  `build_pantah.sh`.

Config delta: stock config (from IKCONFIG) gives 23 errors / 59 warnings from
`mer_verify_kernel_config`; the fragment carries the standard delta (kernel-config.md §
The config delta) plus:

- **Poison list `FANOTIFY`, `NET_L3_MASTER_DEV`** — with them on, 3145 exported CRCs drift
  and all 203 stock modules fail; with them off, 0 drift (kmi-crc-matching.md § Poison
  options). Consequences: no fanotify, no VRF.
- `# CONFIG_MODULE_SIG_PROTECT is not set`: with it on, Wi-Fi/BT never loaded in an early kit
  although every CRC matched; found here, confirmed off in the built kernel's IKCONFIG
  (kmi-crc-matching.md § A failure class invisible to CRC checks: MODULE_SIG_PROTECT).
- `CONFIG_UEVENT_HELPER=y` (mdev hotplug), `CONFIG_BT_HCIVHCI=m` (bluebinder's `/dev/vhci`;
  the Kleaf route adds `hci_vhci` to the GKI module lists in `build-bootimg.sh`).

KMI results:

| Build | Result |
|---|---|
| Stock config, from source, manifest pin (6.1.124, `a4662a84a`) | 201/203 factory `vendor_boot` DLKM modules load-compatible, 0 CRC mismatches |
| The two failures | `vh_mm.ko`, `vh_sched.ko`: import vendor-hook tracepoints (`android_rvh_setscheduler_prio`, `android_trigger_vendor_lmk_kill`, `android_vh_calculate_totalreserve_pages`) missing at the pin |
| Bumped to `android14-6.1-2026-06_r7` (6.1.172) | **203/203, 0 CRC drift, +454 new exports** (add-only KMI growth) |

The factory modules (ab14305268) were built against a newer android14-6.1 tag than the
manifest pin, and the factory kernel is yet another build (ab14219743) (kernel-build.md §
Vendor-hook modules and the ACK tag). Pin bump:
`git fetch --depth=1 <remote> android14-6.1-2026-06_r7 && git checkout FETCH_HEAD` in `aosp/`.

Kleaf traps on the bumped pin:

- After a `repo sync`, re-checkout the tag and re-apply the `modules.bzl` ppp/l2tp trim (the
  checkout reverts `aosp/modules.bzl`; the `common/modules.bzl` edit persists).
- The full dist fails on the bumped pin (`DWC3_LLUCTL` redefined, -Werror, in soc/gs dwc3; a
  VLA in s3c2410_wdt). Use the kernel-only output, not `out/bluejay/dist/`.
- Option B (own vendor modules, kernel-build.md § Option B) would be built at the
  manifest-matched 6.1.124 state, where the full dist succeeds.

`modules.load` is not dependency-ordered: 335 hard-dependency pairs listed backwards across
99 modules, plus ~15 `softdep pre:` edges; the initramfs loader resolves the order up front
(kernel-modules.md § `modules.load` is a list, not a dependency order).

## Boot image

Layout class: boot-images.md § Class 2 — A12-launch GKI.

| Image | Content (stock) |
|---|---|
| `boot.img` | header v4, kernel only, ramdisk size 0 |
| `vendor_boot.img` | v4; `vendor_ramdisk00` PLATFORM (25 MB: first-stage `/init`, sepolicy, recovery, `first_stage_ramdisk/`), `vendor_ramdisk01` DLKM (5.9 MB: 203 early modules incl. aoc, exynos, UFS under `lib/modules`); dtb (536 KB) |

Vendor cmdline (from vendor_boot): `console=ttySAC0,115200`, `printk.devkmsg=on`,
bootconfig `androidboot.load_modules_parallel=true`, `androidboot.boot_devices=14700000.ufs`,
and module options such as `ufs_pixel_fips140.fips_first_lba=…` and
`exynos_drm.panel_name=samsung-s6e3fc3_6a` that the init passes to the modules it loads.

Shipped: `boot-bluejay-luneos.img` (~23.5 MB, header v4) = our 6.1.172 kernel + the LuneOS
initramfs as the boot ramdisk, packed with **no kernel command line**: what LuneOS needs is in
`CONFIG_CMDLINE`, on the assumption that the Pixel bootloader drops unrecognised arguments
(kernel-config.md § The kernel command line). The initramfs mirrors
`/dev/trusty-log0` into kmsg so a Trusty panic reason survives into pstore.

## Vendor and GSI

Vendor HAL surface, read from the factory `vendor.img`: hal-userspace.md § HIDL vs AIDL. The
composer is HIDL, so the display path is sargo's; Bluetooth (AIDL-only, bluebinder is HIDL)
and sensors (AIDL multihal) are not boot-blocking.

No VNDK (A15+ vendor) → Halium 16 GSI (`halium_arm64`); gbinder ApiLevel comes from the
vendor at boot (hal-userspace.md § Binder and gbinder). The open unknown is the Mali-G78 blob
under the hybris linker; carry the Mali patch set from day one (graphics.md § Mali under
libhybris). The A12+ ashmem fix applies (debugging.md § 2.4 Read the container's logcat).

## Yocto

Layer `meta-google`, `MACHINE=bluejay` (`meta-google/conf/machine/bluejay.conf`); the pattern is yocto.md § GKI device
machines.

```
MACHINE=bluejay bitbake luneos-bootimg-gki     # kernel, boot image, debug image
```

`ANDROID_BOOTIMG_INIT_BOOT = "0"` → one combined `boot.img`. The rootfs is the generic
`halium-arm64` one. The first images were hand-built by `build-bootimg.sh` (tools.md §
build-bootimg.sh); its init patches are upstream in `initramfs-scripts-halium`, and it now
applies them through `apply_if_needed()`, which treats "previously applied" as success.

## Install

Pure fastboot (installing.md § Flash steps per layout class): `install.sh` flashes vbmeta
(verification off) → `boot` → `userdata-luneos.img` (3,774,873,600 B ext4 holding
`rootfs.img` + `android-rootfs.img`, grows on first boot) → reboot. The kit is the same as
panther's except for the single boot image. `fastboot boot boot-bluejay-luneos-debug.img`
gives the initramfs shell without flashing. The older route — `fastboot format:ext4
userdata`, boot the debug image, `adb push` the two images — still works and skips the
resize path.

**Anti-rollback** (installing.md § Anti-rollback): bumped by Android 13 and again by the May
2025 update, so a device on Android 16 cannot boot anything older than the May 2025 A15 build.
There is no downgrade ladder: the port targets the current kernel, vendor and GSI.

Revert: stock `boot.img` and `vbmeta.img` (no flags) from the bp4a factory zip, then
`fastboot -w`.

## Open issues

- Display on Mali-G78 under libhybris: no production precedent above Valhall G57/G68.
- Whether the `MODULE_SIG_PROTECT` fix brings up Wi-Fi/BT on the device: the CRC check
  proves it broke nothing; only a boot proves it fixed anything.
- Bluetooth needs an AIDL path in bluebinder; sensors need sensorfwd's AIDL backend.
- Plan B for graphics: postmarketOS boots bluejay with panel and touch on a near-mainline
  6.18 kernel via simpledrm (gs101-mainline); Mesa panfrost has no G78 model entry yet.

## Android 12 vendor (SD2A), Dec 2026

A remote tester's phone runs stock Android 12 **SD2A.220601.002.B1** (bootloader
`bluejay-1.1-8419703`, kernel `5.10.66-android12-9-00007-g66c74c58ab38-ab8262750`) and stays
there: every build from Android 13 on bumps anti-rollback (installing.md § Anti-rollback). The
6.1/bp4a kit cannot boot it, so it got its own kit, built and debugged over eight rounds
(2-3 Dec 2026). The SD2A factory zip was no longer on Google's page; the Wayback Machine had it
(installing.md § Old factory images).

**Status after round 7 (3 Dec):** LuneOS UI (First Use) up, 208/208 `vendor_boot` modules
loaded; sluggish, camera, sensors and BT not working. Round 8 (fresh userdata with a journal,
`/dev/vhci`, the fixes below) is with the tester.

### Kernel

- ACK `kernel/common` at **`66c74c58ab38`**, the stock commit, + `gki_defconfig` + the 6.1
  LuneOS fragment ported to 5.10; `LOCALVERSION` reproduces the stock release string; clang
  r416183b. **0 of 436 stock modules fail** (`vendor_boot` DLKM 208 + `vendor_dlkm` 228).
- **5.10 poison: `NETFILTER_NETLINK_ACCT`** (and `NETFILTER_XT_MATCH_NFACCT`, which needs it).
  The fragment as-is drifted 2579 of 13994 exported CRCs: on 5.10 the option adds
  `nfnl_acct_list` to `struct net`; 6.1 moved it to per-net storage, so it is clean there.
  Without the two, 0 drift. `CHECKPOINT_RESTORE` is clean on 5.10 (kernel-config.md § Poison
  options).
- 5.10 has no `MODULE_SIG`/`MODULE_SIG_PROTECT`, so the 6.1 Wi-Fi/BT signing trap does not
  apply, and no `CONFIG_MODPROBE_PATH`, so neither does the pkvm-modprobe fork storm
  (boot-images.md § Init patch history).
- 5.10 GKI has `CONFIG_USB_CONFIGFS_RNDIS=y`: the debug gadget came up RNDIS-only, which macOS
  does not drive. `USB_FUNCTIONS=ecm` in `CONFIG_CMDLINE` fixes it.
- `CONFIG_BT_HCIVHCI=y` for bluebinder's `/dev/vhci` (`BT=y`, no dependencies); verified to
  leave `Module.symvers` byte-identical.
- Google's SD2A kernel has `CONFIG_DEVTMPFS` off.
- Boot images from `luneos-bootimg-gki` with `GKI_KERNEL_IMAGE` pointing at the prebuilt 5.10
  `Image`; no recipe change. Header `os_version` 12.0.0 / 2022-03.

### What each round found

| Round | Symptom | Cause | Fix |
|---|---|---|---|
| 1-4 | stock recovery (`--prompt_and_wipe_data`), no USB | **our `/init` never ran**: the A12 bootloader puts the boot ramdisk right behind the legacy-LZ4 `vendor_boot` ramdisks, and `unlz4` read our gzip header as a block length ("Decoding failed"); the vendor's `/init` ran instead, failed on the LuneOS userdata and asked for recovery | boot ramdisk as **LZ4 legacy** (meta-smartphone 152305d35; debugging.md § 1.10) |
| 1 | "initrd-shell" image did not hold | no console: the debug shell read EOF and init carried on | hold unconditionally in debug builds (186d38289) |
| 2 | reset ~8 s into the debug shell | `panic()` walked `modules.load` raw and loaded `ufs-pixel-fips140` without its `fips_*_lba` options: FMP self-test panic | use `load_kernel_modules()` when there is a `modules.dep` (98361c76f) |
| 5 | **works**: our `/init`, 208/208 modules, userdata found | | |
| 6 | NULL deref in `gpu_dvfs_kctx_init` at 31 s, first GPU client | Mali container-PID lookup (graphics.md § Mali in a pid namespace) | 4-byte patch of `mali_kbase.ko` (ad7a20179) |
| 7 | UI up, sluggish; camera, sensors, BT dead | corrupt journal-less userdata never fsck'd (below); palm-policy spin; BT service name | below |

Rounds 1-4 were spent on wrong theories (recovery handover, watchdog) because nothing proved
whether our `/init` ran. A test `/init` whose first line is a sysrq reboot settled it in one
round: the phone did not reboot. Since then every kit's ramdisk chain is checked on the host
first, with a small harness that runs `lib/decompress_unlz4.c`'s loop over liblz4 on the real
`vendor_ramdisk00/01` followed by our ramdisk.

### Round 7 in detail

- **Userdata.** The round-1 `userdata-luneos.img` was made with `-O ^has_journal`. Round 6's
  panic hit while the container created `/data` for the first time; 716 ext4 checksum errors
  under `/data/misc` and `/data/vendor` (EBADMSG, ENOTDIR). gatekeeperd, installd, credstore,
  rild, the GPS daemons and the EdgeTPU service crash-looped; the camera HAL aborts in
  `CatNodeWrapper::InitStatic` without EdgeTPU (`/data/vendor/edgetpu/cache`). The boot-time
  check had never run: the kit's ramdisk repack tool had turned `e2fsck` into a 0-byte file
  (debugging.md § Remote bring-up through a tester). Fixes: userdata images keep the journal
  (meta-smartphone 1c428c954; `orphan_file` left off, as before, 883a030b6); the initramfs runs `e2fsck -f` on a journal-less userdata, adds a journal, and logs
  e2fsck's exit code (433d3bede).
- **pulseaudio busy-loop** after the AoC DSP watchdog crash: debugging.md § Stage 5, pattern 6.
- **USB HAL** `android.hardware.usb@1.3-service.gs101` aborts in `UsbGadget::UsbGadget()+116`,
  37 times in 12 minutes, each also running `flags_health_check`; stubbed in
  `stubbed-services.d/bluejay` (fea163cc0; hal-userspace.md § Stubbing). EdgeTPU and darwinn
  are deliberately not stubbed: the camera needs EdgeTPU.
- **Bluetooth:** the A12 BT HAL service is `init.svc.bcmbtlinux-1.1`, which
  `bluebinder_wait.sh`'s `init.svc.*bluetooth` grep never matched, and there is no bdaddr
  property for `bluebinder_post.sh`; both scripts edited in `bluebinder.bb` (meta-webos-ports
  f2aa242b9), from the A16 port's fix 04. This vendor's BT HAL is HIDL, unlike bp4a's.
- **Sensors:** sensorfwd gets -38 from HIDL `sensors@2.1`, whose process logs nothing, and
  leaks an fd per retry until "Too many open files". Open.
- Also open: the AoC DSP watchdog crash; the screen not waking after blanking.

### Fixes that apply to both vendors

- **Mali container-PID fix.** In the initramfs for SD2A, where the driver is in `vendor_boot`
  (ad7a20179), and as a bind mount over `vendor_dlkm` before the container starts for bp4a
  (0d9d2fce8); both only for the known sha256. Details: graphics.md § Mali in a pid namespace.
- **Modem: keep the host network namespace.** Tensor vendors ship `rild_exynos` and `cbd`, not
  `libsec-ril.so`; `rild_exynos` looks up `rmnet0` and logs "RIL RESET by RilApplication Init
  Fail" every 2 s in the container's own namespace, and the Goodix fingerprint HAL fails on its
  netlink socket the same way. `mount-android.sh` keeps `net` when the vendor has
  `bin/hw/rild_exynos` or `bin/cbd` (888fa02b4). Both vendors have both binaries.
- **pkvm-modprobe** exits early for non-modules (b5e5524be): 6.1 only.

The A16 bluejay port (github.com/achunt2143/lunejay, `docs/BOOT-FIXES.md`) found the Mali,
modem, pkvm-modprobe and Bluetooth fixes first; read its list before debugging a Tensor boot.

## Sources

- https://android.googlesource.com/kernel/manifest (branch `android-gs-bluejay-6.1-android16`)
- https://developers.google.com/android/images (factory image `bluejay-bp4a.251205.006`)
- https://github.com/Herrie82/luneos-bootimg-bluejay
- https://github.com/achunt2143/lunejay (the A16 port's boot and hardware fixes)
