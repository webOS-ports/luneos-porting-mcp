# deviceinfo Reference (UBports/HGABT format)

Reference for `deviceinfo` keys: the UBports/HGABT boot and kernel variables LuneOS reuses verbatim, and LuneOS's own runtime keys read by luneos-device-config.

LuneOS's Tier 1 adaptation format deliberately reuses the UBports/postmarketOS
`deviceinfo` variable names **verbatim**, so UBports and pmOS device configs can be
consumed directly and fixes contributed back. This file is the missing reference table:
the `halium-generic-adaptation-build-tools` (HGABT) repo has **no README** — the variable
documentation lives in its `deviceinfo.sample`, captured here, plus the extra variables
its `make-bootimage.sh` consumes. A porter writing a LuneOS `devices/<codename>/deviceinfo`
(or translating a Droidian port) should work from this table.

Sources:
- https://gitlab.com/ubports/porting/community-ports/halium-generic-adaptation-build-tools (`deviceinfo.sample`, `make-bootimage.sh`; default branch `main`)
- https://docs.ubports.com/en/latest/porting/build_and_boot/standalone_kernel_build.html
- https://docs.droidian.org/porting-guide/kernel-compilation/ (kernel-info.mk mapping)

## Basic device information

| Variable | Example / meaning |
|---|---|
| `deviceinfo_name` | `"Smartphone 12Pro 5G"` — marketing name |
| `deviceinfo_manufacturer` | `"UBports"` |
| `deviceinfo_codename` | `"yumi"` — the port's identifier everywhere |
| `deviceinfo_arch` | `"aarch64"` (userland arch) |
| `deviceinfo_kernel_arch` | `"arm64"` (kernel ARCH=) |
| `deviceinfo_halium_version` | `"10"` — Halium generation the port targets |
| `deviceinfo_ubuntu_touch_release` | `"24.04-2.x"` — UT-specific; no LuneOS meaning |

## Kernel source, toolchain and build

| Variable | Meaning |
|---|---|
| `deviceinfo_kernel_source` | git URL of the kernel tree |
| `deviceinfo_kernel_source_branch` | branch to build |
| `deviceinfo_kernel_defconfig` | e.g. `halium_yumi_defconfig` |
| `deviceinfo_kernel_cmdline` | boot cmdline (e.g. `console=ttyMSM0,115200n8 … systempart=/dev/mapper/system`) |
| `deviceinfo_kernel_vendor_cmdline` | vendor_boot cmdline (v3/v4 devices), e.g. `bootopt=64S3,32N2,64N2 …` |
| `deviceinfo_kernel_gcc_toolchain_source` | tarball URL of a GCC toolchain (legacy trees), e.g. Linaro 6.3.1 |
| `deviceinfo_kernel_gcc_toolchain_dir` | directory name inside that tarball |
| `deviceinfo_kernel_clang_compile` | `"true"` → build with clang |
| `deviceinfo_kernel_clang_branch` | AOSP clang prebuilt branch, e.g. `android12L-gsi` |
| `deviceinfo_kernel_clang_revision` | e.g. `r416183b` |
| `deviceinfo_kernel_llvm_compile` | `"true"` → LLVM=1 (full LLVM binutils) |
| `deviceinfo_kernel_use_lld` | `"true"` → link with LLD |
| `deviceinfo_kernel_image_name` | build target/artifact: `Image.lz4`, `Image.gz`, `Image-dtb.gz`, `zImage`… (see the Droidian mapping below — the *right* target is per-device) |
| `deviceinfo_kernel_disable_modules` | `"true"` → build everything in, ship no modules |

## Boot image geometry

| Variable | Meaning |
|---|---|
| `deviceinfo_bootimg_header_version` | 0/1/2/3/4 — drives everything else (see below) |
| `deviceinfo_flash_pagesize` | e.g. `4096` (mindphone: 2048) |
| `deviceinfo_flash_offset_base` | mkbootimg `--base` |
| `deviceinfo_flash_offset_kernel` | `--kernel_offset` |
| `deviceinfo_flash_offset_ramdisk` | `--ramdisk_offset` |
| `deviceinfo_flash_offset_second` | `--second_offset` |
| `deviceinfo_flash_offset_tags` | `--tags_offset` |
| `deviceinfo_flash_offset_dtb` | `--dtb_offset` (header v2) |
| `deviceinfo_bootimg_os_version` | `--os_version`, e.g. `11` |
| `deviceinfo_bootimg_os_patch_level` | `--os_patch_level`, e.g. `2022-12-05` |
| `deviceinfo_bootimg_partition_size` | boot partition size in bytes (also enables the AVB footer) |
| `deviceinfo_bootimg_tailtype` | e.g. `SEAndroid` — appended tail magic some bootloaders want |
| `deviceinfo_bootimg_append_vbmeta` | `"true"` → append a vbmeta blob to the image |
| `deviceinfo_bootimg_has_init_boot_partition` | `"true"` on A13-launch devices → produce a separate `init_boot.img` (ramdisk-only) |
| `deviceinfo_init_boot_partition_size` | e.g. `8388608` (8 MB — panther's real constraint) |
| `deviceinfo_vendor_boot_partition_size` | vendor_boot size (sample uses `$((100*$((2**20))))`) |
| `deviceinfo_bootimg_has_vendor_kernel_boot_partition` | `"true"` on devices with a separate `vendor_kernel_boot` (panther-style) |
| `deviceinfo_ramdisk_compression` | `gzip` or `lz4` — the size escape hatch when init_boot headroom runs out; must match the vendor ramdisk's compression, and lz4 must be the legacy format (debugging.md § 1.10 Ramdisk compression must match) |

## dtb / dtbo handling

| Variable | Meaning |
|---|---|
| `deviceinfo_bootimg_prebuilt_dtb` / `deviceinfo_bootimg_dt` | prebuilt dtb file to embed |
| `deviceinfo_dtb_has_dt_table` | `"true"` → the dtb slot wants an AOSP dt_table, so the raw FDT is wrapped via `mkdtboimg.py create` (mindphone, titanpocket, sm-t220; radon's lk and Qualcomm ABL take a bare FDT) |
| `deviceinfo_dtb_id` / `_rev` / `_custom0`–`_custom3` | dt_table entry metadata |
| `deviceinfo_prebuilt_dtbo` | prebuilt `dtbo.img` to flash |
| `deviceinfo_dtbo` | `"true"` → build dtbo from the kernel tree |
| `deviceinfo_dtbo_ids` | e.g. `"0x0 0x1"` — which overlay ids go into dtbo.img |
| `deviceinfo_skip_dtbo_partition` | `"true"` → device has no dtbo partition |
| `deviceinfo_kernel_use_dtc_ext` | use an external dtc (tree's bundled one too old) |
| `deviceinfo_kernel_apply_overlay` | apply a DT overlay at build time (`build-ufdt-apply-overlay.sh`) |

## Ramdisk, recovery, rootfs

| Variable | Meaning |
|---|---|
| `deviceinfo_prebuilt_boot_ramdisk` | filename of a prebuilt Halium boot ramdisk |
| `deviceinfo_prebuilt_boot_ramdisk_source` | where to fetch it (initramfs-tools-halium continuous release, `initrd.img-touch-ARCH`) |
| `deviceinfo_use_unified_recovery` | `"true"` → UT's unified recovery |
| `deviceinfo_unified_recovery_ui_density` | e.g. `mdpi` |
| `deviceinfo_prebuilt_recovery_ramdisk_source` | recovery ramdisk artifact URL (UBports CI) |
| `deviceinfo_recovery_ramdisk_compression` | `gzip` or `xz` |
| `deviceinfo_has_recovery_partition` / `deviceinfo_recovery_partition_size` | separate recovery partition + size |
| `deviceinfo_rootfs_image_sector_size` | e.g. `4096` |
| `deviceinfo_system_partition_size` | e.g. `3584M` |
| `deviceinfo_use_overlaystore` | `"true"` → enable the marker-file overlay store (see architecture.md, Tier 2 prior art) |

`make-bootimage.sh` additionally consumes `deviceinfo_bootimg_board` (mkbootimg
`--board`) and `deviceinfo_vendor_bootconfig_path` (v4 vendor bootconfig).

## How the header version drives image assembly (HGABT behavior)

- **v0/v1** — legacy offsets, optional `--dt` blob appended.
- **v2** — adds the dtb section + `dtb_offset` (the mindphone recipe; its lk wants a dt_table).
- **v3/v4** — split images: `boot` = kernel(-only), generic ramdisk either in `boot`
  (A11/A12 launch) or in `init_boot` when `bootimg_has_init_boot_partition=true`
  (A13+ launch); vendor ramdisk fragments + dtb live in `vendor_boot`.
- **v4** — adds vendor bootconfig support.
- When partition sizes are set, **AVB hash footers** are appended to the produced images.

This matches the layout classes documented in boot-images.md (bluejay = v4
boot-carries-ramdisk, panther = v4 + init_boot + vendor_kernel_boot, mindphone = v2).

## Translating a Droidian port: kernel-info.mk ↔ deviceinfo

Droidian describes the same axes in its per-device `kernel-info.mk`
(https://docs.droidian.org/porting-guide/kernel-compilation/). Equivalences for a porter
moving a Droidian device onto our format:

| kernel-info.mk | deviceinfo / concept |
|---|---|
| `KERNEL_IMAGE_WITH_DTB` + `KERNEL_IMAGE_DTB` | dtb appended to the kernel image (`Image-dtb.gz`-style builds — dtb appended *before* gzip on older trees); pick `deviceinfo_kernel_image_name` accordingly |
| `KERNEL_IMAGE_WITH_DTB_OVERLAY` + dtbo path | `deviceinfo_dtbo` / `deviceinfo_prebuilt_dtbo` / `deviceinfo_dtbo_ids` |
| `KERNEL_IMAGE_PREBUILT_DT` | Samsung-style prebuilt device tree → `deviceinfo_bootimg_prebuilt_dtb` (+ `deviceinfo_dtb_has_dt_table` when the slot wants a dt_table) |
| build target choice `Image` / `Image.gz` / `Image-dtb.gz` | `deviceinfo_kernel_image_name` — per-device, not a taste choice |
| `DTC_EXT=/usr/bin/dtc` | `deviceinfo_kernel_use_dtc_ext` — same escape hatch for ancient bundled dtc |
| `KERNEL_CONFIG_USE_FRAGMENTS=1` (fragments in a `droidian/` dir) | same shape as our `luneos/luneos_defconfig` Kleaf fragment, but for plain-make Tier B trees |
| `KERNEL_CONFIG_USE_DIFFCONFIG` | fragment-vs-defconfig drift checking |
| packaged clang-android-6.0/9.0/10.0/12.0/14.0 (+ gcc-4.9 fallback; "4.4+ should compile with clang") | `deviceinfo_kernel_clang_*` / `_gcc_toolchain_*` — calibrate the toolchain to the tree's era *before* resorting to source patches (cf. the six mindphone rounds) |

Droidian's documented header-version-by-Android mapping (A≤8→v0, A9→v1, A10/11→v2,
GKI→v3+) agrees with ours, and `KERNEL_BOOTIMAGE_DTB_OFFSET` being needed only for v2
confirms the mindphone recipe.

## HGABT script inventory

All in the repo root; entry point `./build.sh -b workdir` (downloads toolchains, clones
the kernel per deviceinfo, builds, packs the boot image):

`build.sh`, `build-kernel.sh`, `make-bootimage.sh`, `make-dtboimage.sh`,
`build-tarball-mainline.sh`, `build-ufdt-apply-overlay.sh`, `common_functions.sh`,
`setup_repositories.sh`, `prepare-fake-ota.sh`, `fetch-and-prepare-latest-ota.sh`
(pull vendor bits out of an OEM OTA), `system-image-from-ota.sh`, and `gsi-port-ci.yml`
— a GitLab CI template for ports, worth cribbing when LuneOS sets up per-device
boot-image CI.

## LuneOS runtime keys (read by `luneos-device-config` at boot)

These are LuneOS's own additions. They live in the adaptation's `deviceinfo`
(`/usr/share/luneos/adaptations/<ro.product.vendor.device>/deviceinfo`, shipped by the device
layer's `luneos-device-config` bbappend) and are read by the generators in
`meta-luneos/recipes-core/luneos-device-config`. Every one is **opt-in**: unset
means "derive it" or "leave the shipped value", which is what keeps one shared
`halium-arm64` rootfs correct on every device. Generators can only *shadow*
files that already exist in the rootfs, so a new target file has to be shipped
empty by `luneos-device-config` first.

| Key | Effect |
|---|---|
| `deviceinfo_touchscreen_device` / `deviceinfo_touchscreen_by_name` | pin the touch input node (normally derived from `ID_INPUT_TOUCHSCREEN`) |
| `deviceinfo_key_devices` / `deviceinfo_key_devices_by_name` | pin the key input nodes, `;`-separated; needed when a keyboard also claims a volume key (Q25, MP01) |
| `deviceinfo_display_dpi` / `deviceinfo_display_density` | display density for grid unit derivation |
| `deviceinfo_grid_unit` / `deviceinfo_grid_unit_mm` | explicit grid unit, or its physical size |
| `deviceinfo_device_pixel_ratio` | WebAppMgr / Chromium device scale factor |
| `deviceinfo_target_css_width` | alternative to the ratio: the CSS width apps should get |
| `deviceinfo_compositor_geometry` | e.g. `800x600+0+0r270s1` for a panel mounted rotated; also drives evdevtouch rotation |
| `deviceinfo_force_hwc2` | `1` → `QT_QPA_FORCE_HWC2=1`, stops the compositor opening the hwcomposer HAL a second time (MediaTek: the second `HWCMediator` fights for DRM master; bluejay: the in-process `hwcomposer.gs101.so` takes the pixel display service from the composer service and the under-display fingerprint sensor never lights, device-bluejay.md § Fingerprint) |
| `deviceinfo_hybris_vendor_first` | space-separated library names libhybris takes from `/vendor` before the GSI's (generator `06-hybris-vendor-first`). `"libc++.so libdmabufheap.so"` on bluejay, panther and tegu (hal-userspace.md § Per-device properties and stops from deviceinfo) |
| `deviceinfo_android_props` | space-separated `name=value` properties set before the vendor's daemons start (the Tensor RIL's `persist.radio.multisim.config=dsds` and `persist.vendor.ril.camp_on_earlier=1`) |
| `deviceinfo_android_stop_services` | services to stop that the vendor's init starts by itself and that only crash here (`vendor.usb-gadget-hal`, bluejay's `DM-daemon`) |
| `deviceinfo_binder_ext_plugin` | the ofono-binder-plugin extension and its arguments, e.g. `slsi:manufacturer=Google;model=Pixel 9a;radioExternal=aidl`. For `slsi`: `protocol=2` is the default and matches the Android 16 and 17 Tensor vendors, the Android 12 one needs `protocol=1`; `radioExternal=aidl` where the vendor manifest has `IOemSlsiRadioExternal` only as AIDL (tegu); `vowifi=preferred` for Wi-Fi first |
| `deviceinfo_binder_card_slots` | how many of the modem's card slots to offer. bluejay's modem reports three (tray, eSIM, an empty second eUICC slot that the eSIM page offered as a third SIM): `"2"` |
| `deviceinfo_vowifi_modem` | `"true"`: the modem runs IMS and VoWiFi itself over an ePDG tunnel luneos-vowifi keeps up on the host (Shannon modems with the vendor's `wfc-pkt-router`) |
| `deviceinfo_torch_sysfs_path` | where nyx writes the torch state. `/run/torch-bridge/switch` on the Tensor Pixels, whose flash sits behind the LWIS camera framework with no `/sys/class/leds` node: halium-torch-bridge turns writes into the camera provider's `setTorchMode()` (HIDL or AIDL), and its unit starts only when this line has reached `/etc/nyx.conf` |
| `deviceinfo_display_cutouts`, `deviceinfo_display_corner_radii` | the camera cutout as `"x y w h"` and the four corner radii as `"a;b;c;d"`, in pixels. Take them from the vendor's framework-res overlay (`config_mainBuiltInDisplayCutoutRectApproximation`, `rounded_corner_radius_top`/`_bottom`) |
| `deviceinfo_battery_sysfs_path`, `deviceinfo_battery_extra_sysfs_paths` | nyx battery supplies |
| `deviceinfo_charger_usb_sysfs_path`, `deviceinfo_charger_ac_sysfs_path` | nyx charger supplies |
| `deviceinfo_battery_critical_percent` | batteryd's percentage shutdown; `0` disables it (MP01: gauge reports -1) |
| `deviceinfo_als_calibration` | light-sensor scale for the cover glass |
| `deviceinfo_binder_slots`, `deviceinfo_binder_radio_interface`, `deviceinfo_binder_signal_strength_range` | ofono-binder-plugin topology and signal curve |
| `deviceinfo_binder_interface_type` | `hidl` or `aidl`; unset = whichever form registers (connectivity.md § AIDL radio HALs) |
| `deviceinfo_video_call` | `true`/`false` overrides the derived camera capability |
| `deviceinfo_hybris_prefer_vndk` | `1` → `HYBRIS_PREFER_VNDK=1` for pulseaudio (via `/etc/default/pulseaudio.conf`), so the in-process audio HAL resolves the vendor's VNDK libraries. Per device only: it breaks sargo (VNDK 32) |
| `deviceinfo_audio_sample_rate` | adds `rate=<n>` to `module-droid-card` in `webos-system.pa` |
| `deviceinfo_bluebinder_ext_features_page_2_mask` | `BLUEBINDER_LOCAL_EXT_FEATURES_PAGE_2_MASK`: bits bluebinder clears from Read Local Extended Features page 2 (byte 0 = top byte) |
| `deviceinfo_bluebinder_local_commands_set` | `BLUEBINDER_LOCAL_COMMANDS_SET`, `<octet>:<hex>,...` added to Read Local Supported Commands |
| `deviceinfo_android_skip_services` | container services `start-android-hals.sh` must not start (hal-userspace.md § Derive, don't ship) |
| `deviceinfo_hardware_egl` | which `libGLES_*` to use when the vendor sets no `ro.hardware.egl` (soc-mediatek.md § Userspace and vendor keys) |
| `deviceinfo_hwc_no_hw_fb` | `1` → libhybris' hwcomposer window leaves out `GRALLOC_USAGE_HW_FB` (goyavewifi) |
| `deviceinfo_fb_kick` | `1` → `luneos-fb-kick` pans the framebuffer once the compositor is up (goyavewifi) |
| `deviceinfo_touch_rotate` | evdevtouch rotation (`0` = none, or 90/180/270); overrides the default taken from `deviceinfo_compositor_geometry`, which double-rotates taps where the compositor already carries touch (tangorpro) |
| `deviceinfo_alsa_mixer_init` | `Control=v[,v];…` set at boot, for HALs that touch no ALSA control (Q25) |
| `deviceinfo_key_actions`, `deviceinfo_keyboard_layout` | key remaps such as `Key_HomePage=call.hangup`, and the hardware keyboard layout (Q25) |
| `deviceinfo_backlight_outdoor_scale` | scale of the brightness setting outdoors (MP01: 25% on a reflective panel) |

Devices whose machine builds its own rootfs (the 32-bit ports, e.g. mindphone) can use
a machine package instead; devices on the shared `halium-arm64` rootfs (MP01,
tissot-halium, mido-halium; hal-userspace.md § Binder and gbinder) must use these keys, because a machine package never
reaches that rootfs.

## When the compositor starts but ignores the touchscreen

`surface-manager.env` ships a **placeholder** touch node, and
`luneos-device-config`'s `20-surface-manager-env` generator substitutes the real
one at boot, derived from the single input device advertising
`ID_INPUT_TOUCHSCREEN`. Two ways that goes wrong:

**An old rootfs whose placeholder was a plausible node.** The placeholder used
to be `/dev/input/event1`, which is the touchscreen on sargo - so on any device
where it is not, the compositor starts, draws, and silently ignores the panel.
It is now `/dev/input/PLACEHOLDER`, deliberately invalid, so the failure is
obvious rather than plausible. If you see a real `eventN` in that file, the
rootfs predates that change and the node is not evidence of anything.

**A crowded input space.** A keyboard phone can have many input nodes, with the
touchscreen not the obvious one — athena has seven, and its `event1` is `touch_keypad`
(capacitive keys), exactly what the old placeholder hit (see device-athena.md). A name
that sounds like a touch device is the shape of trap that survives review.

Pin by **name**, never by number - numbering shifts with which drivers register
on a given boot, and the code prefers names anyway
(`deviceinfo_touchscreen_by_name`, `deviceinfo_key_devices_by_name`).
Adaptations all ship together in the generic rootfs and are selected at runtime, so
adding one needs no machine-specific rootfs.

**Adaptations are keyed by `ro.product.vendor.device`, not the codename.** On a GSI
`ro.product.device` is the GSI's (`halium_arm64`), so `luneos-device-config` reads the
vendor's property. Google and Xiaomi put the codename there; OnePlus does not
(`OnePlus6T` for fajita), and an adaptation directory named after the codename is then
never read — the log says "no adaptation for '<name>'" and the device silently runs on
Tier 0 alone. Check `ro.product.vendor.device` on every new port and name the
adaptation directory after it; the Yocto MACHINE keeps the codename. (Found on fajita;
see device-fajita.md.)

Before pinning, check whether the generator ran at all: the unit is
`luneos-device-config.service`, enabled via `/etc/systemd/system/basic.target.requires`
(`RequiredBy=basic.target`), not a `*.wants` directory - so looking only in
`multi-user.target.wants` will wrongly suggest it is disabled.

## Dead configuration keys fail quietly

A key that nothing implements is accepted by the file and ignored by the
program. LuneOS's `connman-conf/main.conf` carries

```
# We're supplying our own wpa-supplicant configuration file here which adds
# some tweaks for running wpa-supplicant like enabling the cli interface …
WpaSupplicantConfigFile=/etc/wpa_supplicant.conf
```

`WpaSupplicantConfigFile` exists nowhere else in the tree - no patch, and not in
upstream connman 2.0 - so the tweaks the comment promises have never been
applied. connman does say so, once, at startup:

```
connmand: Unknown option WpaSupplicantConfigFile in /etc/connman/main.conf
```

Worth grepping your own config files for keys that appear only in the config and
never in the consuming source, particularly ones carrying a comment that
describes behaviour you have never actually verified.

## Cross-references

- Boot-image assembly per layout class, initramfs patches, AVB: see boot-images.md.
- Kernel fragment content and KMI constraints (what a `deviceinfo`-driven Tier B build
  may set that a Tier A GKI build must not): see kernel-config.md and kmi-crc-matching.md.
- Where deviceinfo sits in the adaptation tiers (Tier 1: only what cannot be read off a
  running device): see architecture.md.
- How the nyx keys reach the modules (`/etc/nyx.conf`): see nyx-modules.md.
