# Device: bluejay (Google Pixel 6a, Google Tensor gs101)

Google Pixel 6a (`bluejay`), Tensor gs101, GKI Tier A: UI, dual SIM with IMS, cameras, fingerprint and Waydroid work on Android 16/17 vendors; boots locked to our AVB key; 5.10 kit for Android 12.

The first Tensor port in the Halium family (no Halium, UT, Droidian or SFOS port of any Tensor device has shipped). Our own ACK-built kernel and the LuneOS initramfs go in `boot`; everything vendor-side stays stock. It is the working reference for one kernel per KMI: the same kernel binary serves panther (device-panther.md). Boot-image tooling and the original hand build: github.com/Herrie82/luneos-bootimg-bluejay.

## Status (as of 28 Dec 2026)

On the 6.1 kernel with an Android 16 or 17 vendor. Each line names where the result is
recorded; which factory build a test ran on is given where the record has it. The owner
reports the phone fully working on 28 Dec 2026, suspend untested; lines marked "per the owner"
rest on that report alone. The Android 12 kit has its own section below.

| Area | State | Notes |
|---|---|---|
| Kernel, initramfs, modules | works (hardware) | LZ4-legacy boot ramdisk (§ Boot image); every stock module of CP1A.260405.005 and CP4A.261205.008.B2 resolves (§ Kernel) |
| Display / UI | works (hardware) | needs the `mali_kbase` patch for the exact factory build and `deviceinfo_hybris_vendor_first` (§ Vendor and GSI); booted to the UI on the Halium 17.0 GSI built the day before `20261220-1` |
| Modem | works (hardware, 20 Dec) | both SIMs at once: Lebara in the tray and Lycamobile on the eSIM, both on LTE with IMS, data on the first, across a cold boot (§ Telephony) |
| VoWiFi | works per the owner (28 Dec 2026) | modem mode through ofono-binder-plugin-ext-slsi; the ePDG tunnel is recorded as up on a bluejay |
| Wi-Fi | works | the VoWiFi tunnel and Waydroid downloads ran over it |
| Bluetooth | works per the owner (28 Dec 2026) | needs `gki-hci-vhci`: no stock partition ships `hci_vhci.ko` |
| Cameras | work (hardware, 19 Dec) | cameraserver finds 2, both take pictures; on the 16.0 GSI an Android 17 vendor needed Android 17's `libcamera_metadata.so` (§ Vendor and GSI) |
| Fingerprint | works (hardware, 28 Dec) | enrolling, unlocking, a wrong finger, five misses then PIN; needs `deviceinfo_force_hwc2` (§ Fingerprint) |
| Face unlock | works on the CPU (26 Dec) | libfart with TensorFlow Lite; the image has no `libneuralnetworks.so`, so no NNAPI |
| NFC | works per the owner (28 Dec 2026) | tag reading fixed on the Android 16 vendor in meta-webos-ports a387bc842; the HIDL path of the Android 12 vendor has not run |
| Torch | works per the owner (28 Dec 2026) | halium-torch-bridge; the LED was first seen lit by the lunejay port on Android 16 |
| Waydroid | works | two cameras through the camera APEX's provider; lock-screen PIN through the KeyMint bridge after the biomd fix (§ Waydroid) |
| Locked bootloader | boots, yellow state (24 Dec) | LuneOS's own AVB key, rootfs in `super` (§ Locked bootloader); the image build is still scratch scripts |
| Audio, sensors, GNSS | works per the owner (28 Dec 2026) | |
| Suspend | untested | |

## Platform facts

Read from factory image `bluejay-bp4a.251205.006` (Android 16 QPR2). Later builds worked with: CP1A.260405.005 (Android 16), CP4A.261105.040.A1 and CP4A.261205.008.B2 (Android 17, both with bootloader `bluejay-17.0-16466738`), and SD2A.220601.002.B1 (Android 12, below).

| Fact | Value |
|---|---|
| SoC / GPU | Google Tensor gs101 / Mali-G78 (big-Valhall) |
| Launch layout | A12-launch: no `init_boot`; `boot` (67 MB partition), `vendor_boot` (67 MB), `dtbo`, `vendor_dlkm`, real `super` |
| Stock kernel | `6.1.145-android14-11-gc1de4747ac59-ab14219743`, LZ4 Image, clang 17.0.2 → KMI `android14-6.1`; `CONFIG_MODVERSIONS=y`, `MODULE_SIG_FORCE` not set |
| Console | `ttySAC0` (vendor cmdline); no serial console reachable on the phone |
| Vendor API | `ro.board.api_level=202504`, no `ro.vndk.version` |
| Userdata | 118,398,996,480 B (`sda27`); `super` 8,531,214,336 B (`sda26`); `boot_a` 67,108,864 B (`sda13`) |
| Panel | 1080x2400, punch hole: cutout rectangle `480 0 145 118`, corner radii 47 px top, 48 px bottom (the vendor's framework-res overlay) |
| SIM | nano-SIM tray + one eSIM; the modem reports three card slots (§ Telephony) |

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
initramfs as the boot ramdisk. The ramdisk is **LZ4 legacy** (`GKI_RAMDISK_COMPRESSION =
"lz4-legacy"`, what `lz4 -l -12` writes), as the vendor ramdisks and Google's own boot ramdisk
are: the Android 12 bootloader puts it straight behind them and the kernel's unlz4 fails on a
gzip one (§ Android 12 vendor; debugging.md § 1.10). The gzip kits did boot with the Android 16
bootloader, presumably because it leaves zero padding between the ramdisks (not verified).
With `AVB_SIGNING_KEY` set the image gets a signed AVB footer for the 64 MiB partition
(`GKI_BOOTIMG_AVB_PARTITION_SIZE = "67108864"`; § Locked bootloader). It is packed with **no kernel command line**: what LuneOS needs is in
`CONFIG_CMDLINE`, on the assumption that the Pixel bootloader drops unrecognised arguments
(kernel-config.md § The kernel command line). The initramfs mirrors
`/dev/trusty-log0` into kmsg so a Trusty panic reason survives into pstore.

## Vendor and GSI

Vendor HAL surface, read from the factory `vendor.img`: hal-userspace.md § HIDL vs AIDL. No
VNDK (A15+ vendor); the GSI is the shared one, Halium 17.0 since 21 Dec 2026, 16.0 before
(architecture.md § Why Treble makes this possible). gbinder ApiLevel comes from the vendor at
boot. The A12+ ashmem fix applies (debugging.md § 2.4 Read the container's logcat).

What it took to reach the UI and keep it:

- **Mali.** `mali_kbase.ko` oopses the kernel at the first GPU client inside the container's
  PID namespace: no display and a reset every ~32 s. `mount-android.sh` patches known builds
  by sha256, and **each factory build ships its own module**: bp4a, CP1A.260405.005,
  CP4A.261105.040.A1 and CP4A.261205.008.B2 have entries. Check the table before booting any
  other build (graphics.md § Mali in a pid namespace).
- **Vendor-first libraries.** The Android 16 and 17 vendors' `mapper.pixel.so` and
  `libGLES_mali.so` need symbols the Halium 16 GSI's `libc++.so` and `libdmabufheap.so`
  lack; `deviceinfo_hybris_vendor_first="libc++.so libdmabufheap.so"`. Checked against both
  factory images: CP1A's vendor `libc++.so` exports everything the GSI's does; CP4A's lacks
  four `std::__time_get_storage` symbols no library uses; the vendor `libdmabufheap.so`
  lacks only the `ion_*` functions, which the GSI's one user also gets from `libion.so`.
- **Host network namespace.** `rild_exynos` and `cbd` need it (§ Fixes that apply to both
  vendors).
- **pkvm-modprobe.** The 6.1 kernel runs `/system/bin/modprobe` for every
  `request_module()`; the shim's walk of `modules.dep` made probes outlast the
  deferred-probe timeout and `exynos_mct` panicked (boot-images.md § Init patch history).
- **Camera on an Android 17 vendor under the 16.0 GSI.** The HAL writes
  `android.info.deviceType`, new in Android 17, through the GSI's `libcamera_metadata.so`:
  `Error setting tag: ANDROID_INFO_DEVICE_TYPE ... Function not implemented(-38)`, 0
  cameras. `android-gsi-overrides-a17` bound Android 17's library over it (19 Dec) and was
  removed two days later, when the GSI itself became Android 17.
- **Services.** Stopped: `DM-daemon` and `vendor.usb-gadget-hal` (338 core dumps in half an
  hour on 19 Dec before that). Stubbed in `stubbed-services.d/bluejay`: the USB gadget HAL and
  `modem_logging_control` (exiting stub). Not started: the `bugreport` key chord service,
  which had left 19 bug-report zips in `/data`, and `usb_accessory_utils`. All in
  hal-userspace.md § Stubbing a service vs not starting it and the two sections after it.

### Telephony

Shannon modem behind `rild_exynos`; ofono-binder-plugin with the SLSI extension
(`deviceinfo_binder_ext_plugin="slsi:manufacturer=Google;model=Pixel 6a"`; protocol 2 for the
Android 16 and 17 vendors, the Android 12 one needs `protocol=1`).

- **IRadio 1.6**, not the generator's 1.4 cap (`deviceinfo_binder_radio_interface="1.6"`):
  the IMS data call needs 1.6's `setupDataCall` with a traffic descriptor naming the APN;
  with 1.4 the modem refuses it (cause 2253). An AIDL radio ignores the key.
- **Two card slots, not three.** The modem reports three; the vendor overlay's
  `non_removable_euicc_slots` is `1,2` (tray, eSIM, an eUICC slot that never reported a
  card), and the eSIM page offered the third as a SIM. `deviceinfo_binder_card_slots="2"`.
- **DSDS and early camping** through `deviceinfo_android_props`:
  `persist.radio.multisim.config=dsds` gives each SIM its own modem (`/ril_0`, `/ril_1`);
  the vendor leaves it unset and then oFono can only switch slots.
  `persist.vendor.ril.camp_on_earlier=1` is what Android sets on gs101 in the product
  partition; without it the second modem sometimes came back on 2G (numbers in
  hal-userspace.md § Per-device properties and stops from deviceinfo).
- **VoWiFi** in modem mode (`deviceinfo_vowifi_modem="true"`, `luneos-vowifi`): the modem
  runs IMS itself over an ePDG tunnel the host keeps up through the vendor's
  `wfc-pkt-router`. charon must not load strongSwan's `resolve` plugin: it wrote the
  ePDG's IMS-internal DNS servers into connman's `resolv.conf` and left it empty afterwards,
  so Waydroid's dnsmasq had no servers (meta-webos-ports 470aec4c0).
- The Phone app dials on oFono's default voice modem, not on `/ril_0` (d8bc78d82): with the
  only SIM in the second slot every call failed with `RCM_E_SUBSCRIPTION_NOT_AVAILABLE`.

### Fingerprint

Optical under-display Goodix sensor, AIDL HAL, served by biomd and webos-fingerprint-adapter.

- **`deviceinfo_force_hwc2="1"`.** Without it surface-manager loads `hwcomposer.gs101.so`
  in-process for a version probe; that copy registers
  `com.google.hardware.pixel.display.IDisplay/default` in place of the composer service's and
  never drives the panel. The HAL lights the sensor through that service: `setLhbmState: wait
  for power mode on timeout`, then `GF_ERROR_UI_READY_TIMEOUT`, and no finger is read. With
  it the sensor lights within 110 ms (19 Dec).
- On the Android 12 vendor the AIDL HAL (version 1) does not light the sensor itself
  (`halControlsIllumination 0`); biomd turns on the panel's local HBM (`local_hbm_mode`).
  Until then every capture was too dark (`IMAGER_DIRTY`, `NOT_LIVE_FINGER`).
- biomd waits for the HAL between challenge requests (the Pixel 6a's drops one that comes too
  early, which left the sensor dark when enrolling right after the PIN), reports a wrong
  finger as a miss so the lock screen counts it, and agrees the KeyMint shared secret at
  startup (hal-userspace.md § KeyMint shared secret).

### Waydroid

- The AIDL camera provider is declared only in the camera APEX's VINTF fragment; Waydroid
  reads the host APEXes' fragments through the Halium container now: back and front camera
  through `ICameraProvider/internal/0` (meta-webos-ports b471086f2).
- Without SELinux an app's own `PTRACE_TRACEME` makes zygote its tracer and the app hangs at
  its first signal (Klarna, in its selfie step); seccomp returns EPERM for TRACEME only
  (28e1d99cc).
- The host binder bind cannot be dropped here: the composer is reached over `host_binder`,
  and dropping it takes the display down (307741d24).
- Real FBE for the Android `/data` is proven in prototype: the 6.1 kernel has the v2 fscrypt
  keyring ioctl (24ef8c328).

## Yocto

Layer `meta-google`, `MACHINE=bluejay` (`meta-google/conf/machine/bluejay.conf`); the pattern is yocto.md § GKI device
machines.

```
MACHINE=bluejay bitbake luneos-bootimg-gki     # kernel, boot image, debug image
```

`ANDROID_BOOTIMG_INIT_BOOT = "0"` → one combined `boot.img`. `bluejay.conf` recommends
`luneos-vowifi` and `gki-hci-vhci` (our `hci_vhci.ko` with a oneshot that loads it after the
stock `bluetooth.ko` and before bluebinder; no stock partition ships the module, and the 5.10
kit has it built in), and the adaptation is
`luneos-device-config`'s `adaptations/bluejay/deviceinfo`. The rootfs is the generic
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

## Locked bootloader

The phone boots LuneOS with the bootloader **locked** to LuneOS's own verified-boot key:
`androidboot.vbmeta.device_state = "locked"`, `androidboot.verifiedbootstate = "yellow"`,
read from the phone on 24 Dec 2026 (kit `bluejay_20261222_a16-10-locked`, slot a). The signing
side is in boot-images.md § Signing with our own AVB key.

**The chain.** `avb_custom_key` (`avb-pkmd-bluejay.bin`, 1032 bytes, RSA 4096, flashed once
while unlocked) → `vbmeta_a` signed with our key, flags 0, which chains `boot` (rollback
index location 2, our key, footer on `boot_a`) and `vbmeta_vendor` (location 3, our key, a
hashtree over the factory vendor image), and carries Google's factory digests unchanged for
`abl`, `bl1`, `bl2`, `bl31`, `dtbo`, `gsa`, `ldfw`, `pbl`, `tzsw`, `vendor_boot` and the
`vendor_dlkm` hashtree. The bootloader only checks the key `vbmeta_a` is signed with against
`avb_custom_key`. There is no chain to `vbmeta_system`.

**Not verified:** the LuneOS rootfs (`luneos_a`, mounted read-only but with no hashtree),
`pvmfw_a` (its hash was in the factory `vbmeta_system`) and userdata.

**The rootfs lives in `super`**, because locking and unlocking wipe userdata. `super` is
rebuilt with `lpmake` to the factory geometry, slot a only, Google's `system_a`,
`system_ext_a` and `product_a` gone:

| Logical partition | Byte offset in super | Size (bytes) | Contents |
|---|---:|---:|---|
| `vendor_a` | 1048576 | 644063232 | factory vendor image, byte for byte |
| `vendor_dlkm_a` | 645922816 | 53780480 | factory vendor_dlkm image, byte for byte |
| `luneos_a` | 700448768 | 6442450944 | LuneOS rootfs (ext4), the GSI inside at `/var/lib/lxc/android/android-rootfs.img` |

The initramfs cannot map `super`'s logical partitions (no dmsetup, no
parse-android-dynparts), so it loop-mounts the rootfs straight from the `super` block device:
`systempart=super-offset:700448768:6442450944` in the boot header's command line
(initramfs patch 0008, meta-smartphone 38c187749). **The offset must equal `luneos_a`'s real
offset**: rebuilding `super` with other sizes or order moves it, and then the boot image has
to be rebuilt and signed again. Patch 0009 reformats a userdata that has no filesystem, with
the rootfs's own `mke2fs`; before it the boot hung after adbd came up, as `/data` could not
mount. Both patches are inert without `systempart=super-offset:`. The first boot after a wipe
rebuilds `/var`, `/home` and `/media/internal` from the rootfs.

**Install order** (unlocked, slot a): `fastboot reboot fastboot` (`super` can only be
written from fastbootd) → flash `super` → `boot_a` → `vbmeta_a` → `vbmeta_vendor_a` →
`avb_custom_key` if not enrolled yet → `fastboot -w`, reboot and check LuneOS comes up
(orange) → `fastboot flashing lock`, confirm on the phone: userdata is wiped and it boots
yellow.

**While locked:** never erase or replace `avb_custom_key`; a locked phone whose images do not
match it will not boot. Rollback indexes are build timestamps (`vbmeta_a` 1797724800,
`boot_a` 1797897600 on that kit); the phone stores the index of what it booted and refuses
anything older, so going back to an older boot image means unlocking first.

**Not in the layers yet:** only the two initramfs patches are. The rootfs-in-super image,
`super.img`, the vbmeta signing run and the boot command line are made by scratch scripts.

## Open issues

- The locked install is not a build target, and the rootfs is not verified (§ Locked bootloader).
- Suspend is untested.
- Why `android.hardware.usb.gadget-service.gs101` aborts in its constructor was not found
  out; it is stubbed, since LuneOS sets the gadget up on the host.
- `modem_logging_control`'s exiting stub was tested live, not yet from a cold boot.
- NFC on the Android 12 vendor (HIDL `nfc@1.2-service.st`): `coreInitialized()` was called
  with no argument and the ST54J faulted every half second; fixed in nfcd-binder-plugin
  (meta-webos-ports 1fc7cd285), tested only on a Pixel 9a's AIDL HAL.
- Whether the 17.0 GSI still needs `deviceinfo_hybris_vendor_first` is not checked for
  bluejay's vendors; the Pixel 9's cp3a vendor still needs `libdmabufheap.so` from it.

## Android 12 vendor (SD2A), Dec 2026

A remote tester's phone runs stock Android 12 **SD2A.220601.002.B1** (bootloader
`bluejay-1.1-8419703`, kernel `5.10.66-android12-9-00007-g66c74c58ab38-ab8262750`) and stays
there: every build from Android 13 on bumps anti-rollback (installing.md § Anti-rollback). The
6.1/bp4a kit cannot boot it, so it got its own kit, built and debugged over eight rounds
(2-3 Dec 2026). The SD2A factory zip was no longer on Google's page; the Wayback Machine had it
(installing.md § Old factory images).

**Later rounds.** On 5 Dec the Android 12 vendor registered IMS, with VoLTE calls and incoming
SMS over IMS (IRadio 1.6, § Telephony). Round 17 (20 Dec) found the dark fingerprint sensor, the
NFC `coreInitialized()` fault and the Phone app dialling on the empty first slot (§ Fingerprint,
§ Telephony, § Open issues); none of those fixes has run on that phone yet.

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
