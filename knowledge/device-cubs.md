# Device: cubs (Google Pixel 11, Google Tensor G6 "malibu")

Google Pixel 11 (`cubs`), Tensor G6, GKI Tier A on android16-6.12: the kernel builds with Rust and matches every stock CRC host-side; nothing has run on hardware.

The first android16-6.12 machine, and worth reading for that alone: the toolchain, and the two Kleaf settings without which no CRC matches, are in kernel-build.md § android16-6.12. It is also the first Pixel here with PowerVR graphics and a MediaTek modem.

## Status (as of 28 Dec 2026)

| Area | State | Notes |
|---|---|---|
| Kernel | built; KMI clean host-side | 0 CRC mismatches, 0 unresolved, 24,980 symbol uses against each of two factory builds |
| Boot images, machine, adaptation | written from the factory images | no Pixel 11 has run them |
| Everything else | untested | |

## Platform facts

Read from factory images `cp4a.261205.008.b2` and `cp4a.261105.040.d1` (8 Dec 2026).

| Fact | Value |
|---|---|
| Stock kernel | GKI android16-6.12, 6.12.81, KMI generation 6, `CONFIG_RUST=y`, Clang 19.0.1 r536225, `CONFIG_PAHOLE_VERSION=125` |
| GPU | Imagination PowerVR (`/vendor/lib64/egl/lib*_powervr.so`), not Mali: the `mali_kbase` patch does not apply |
| Modem | MediaTek (`mtkfusionrild`): AIDL `IRadio*` V5 with `slotN`, `imsSlotN` and `seN` instances, plus `vendor.mediatek.hardware.mtkradioex.*` AIDL |
| Storage | `fstab.malibu`: `/data` is a multi-device f2fs on zoned UFS (`zoned_device` plus `userdata_exp.*`); the size of the plain userdata partition is not in the factory image |
| Console | none: the stock `vendor_boot` command line names no `console=` |
| Panel | `ro.vendor.primarydisplay.preferred_mode=1080x2424x120@120`; cutout rectangle `484 0 110 173`; corner radii not read (binary dimens) |
| HALs | NFC `nfc2-service-default`, fingerprint `qfp-daemon`, GNSS `android.hardware.gnss-impl-mediatek`, eSIM |

## Kernel

`linux-halium-gki_6.12.bb` builds the stock commit (`da51e9e5`, cp4a.261205.008.b2) with the
pinned Clang, pahole, rustc 1.82.0.p2 and bindgen; `cubs.conf` sets
`PREFERRED_VERSION_linux-halium-gki = "6.12%"`. The fragment is the Pixel 6.1 one, and every
symbol in it exists in the 6.12 Kconfig at the stock commit. Bluetooth and rfkill stay
modules, as stock: the Wi-Fi (cfg80211, bcmdhd4383/4390) and BT power (nitrous) modules
depend on Google's `system_dlkm` `rfkill.ko`. `gki-hci-vhci` ships our `hci_vhci.ko`:
`system_dlkm` has none, and `insmod.sh` loads all of `system_dlkm`, `bluetooth.ko`
included.

KMI: checked against the 4 KiB-page modules of both factory builds (`vendor_kernel_boot`
199, `vendor_dlkm` 122 outside `16k-mode/`, `system_dlkm` 71) plus `hci_vhci.ko`. The
header comment of `cubs.conf` still says the check is to be run; a later change in the same
commit (meta-smartphone bf7fcb39c) ran it.

## Boot image

Class 3 (boot-images.md § Class 3 — A13-launch GKI). Stock: `boot.img` kernel only (LZ4),
`init_boot.img` 8 MiB with an LZ4-legacy ramdisk of about 2.9 MB, `vendor_kernel_boot` with
the dtb and 199 modules, `vendor_boot` with the first-stage ramdisk and a `16K` fragment
LuneOS does not use. Our `init_boot` ramdisk is gzip, as panther's, whose 4.2 MB gzip
`init_boot` boots under an Android 17 Pixel bootloader; the stock kernel has `RD_GZIP`.

## Vendor and GSI

Android 17 vendor, no VNDK, the shared GSI.

- **Vendor-first libraries.** `mapper.pixel.so` and PowerVR's `libufwriter.so` /
  `libcustomer_gralloc_ddk_api.so` need the same two symbols as on panther. Checked with a
  load simulation against GSI 20261202: GSI-first fails exactly there, vendor-first resolves
  everything, the PowerVR EGL and Vulkan libraries included.
  `deviceinfo_hybris_vendor_first="libc++.so libdmabufheap.so"`.
- **Telephony.** ofono-binder-plugin-ext-mtk, whose AIDL path was written on the BraX3.
  Checked against cp4a.261205.008.b2 from the vendor's NDK proxies: all 90 transaction codes
  the plugin uses match, with the same method signatures and parcelable layouts, and the
  services are `IMtkRadioEx*/slotN`. **It stays off** until IMS has been seen working on a
  Pixel 11; then `deviceinfo_binder_ext_plugin="mtk"`. No `luneos-vowifi` in modem mode.
- Torch through halium-torch-bridge, as on the other Tensor Pixels.

## Yocto

Layer `meta-google`, `MACHINE=cubs`; `luneos-bootimg-gki` gives `boot-cubs-luneos.img` and
`init_boot-cubs-luneos.img`. `MACHINE_DISPLAY_PPI = "420"` is the vendor's
`ro.sf.lcd_density`, not a panel measurement.

## Install

Panther's fastboot flow, untried, and dependent on the storage question below.

## Open issues

- Nothing flashed. The recipe said nothing from it should be flashed before the KMI check
  passed; it has passed host-side.
- Whether a single ext4 userdata image works on the zoned layout, and how big the plain
  userdata partition is.
- PowerVR under libhybris: no port has run it.
- The 16 KiB-page kernel and its `16k-mode/` modules are not built or checked.

## Sources

- https://developers.google.com/android/images (factory images `cubs-cp4a.261205.008.b2`, `cubs-cp4a.261105.040.d1`)
- meta-smartphone bf7fcb39c; `adaptations/cubs/deviceinfo`
