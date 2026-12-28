# Device: tegu (Google Pixel 9a, Google Tensor G4 zumapro)

Google Pixel 9a (`tegu`), Tensor G4 zumapro, GKI Tier A on bluejay's android14-6.1 kernel with an Android 17, AIDL-only vendor: fully working per the owner (28 Dec 2026), suspend untested.

The first port whose vendor has no HIDL HAL at all and no hwservicemanager: composer (HWC3), audio, radio, Bluetooth, NFC, fingerprint and KeyMint are all AIDL. A boot-image machine in panther's shape (device-panther.md) that reuses bluejay's kernel (device-bluejay.md); nearly everything it needed was generic and is described in hal-userspace.md, audio-media.md and graphics.md. Its sibling tokay (Pixel 9) follows the same vendor build and has not run on hardware.

## Status (as of 28 Dec 2026)

Each line is what a commit or deviceinfo comment records as seen on the phone, with its date.
The owner reports the phone fully working on 28 Dec 2026, suspend untested; lines marked "per
the owner" rest on that report alone.

| Area | State | Notes |
|---|---|---|
| Kernel, modules | works (hardware) | 330 stock modules + our `hci_vhci.ko`, 0 CRC mismatches (§ Kernel) |
| Container, compositor | works (19-20 Dec) | no failed unit, no core dump after the stub list; ran the Halium 16 GSI first, then the 17.0 build of the day before `20261220-1` |
| HALs | health, audio, sensors and fingerprint HALs come up (19 Dec) | once `prop.halium` sets what they wait for (§ Vendor and GSI) |
| Audio | UI sounds and recording work (19 Dec) | AIDL backend, remapped sink and source |
| Cameras | both take pictures (19 Dec) | with Android 17's `libcamera_metadata.so` bound by hand over the 16.0 GSI's; the 17.0 GSI has its own |
| Fingerprint | works (28 Dec) | enrolling, unlocking, a wrong finger, very short touches, screen off with the finger down, five misses then PIN |
| Modem | both modems powered and online (28 Dec); LTE, IMS registered, data passed (21 Dec, Odido) | DSDS, SLSI extension with AIDL radioExternal |
| VoWiFi | works (20 Dec) | 5 LTE → Wi-Fi → LTE cycles, IMS registered over iwlan and back each time |
| Wi-Fi | works | the VoWiFi cycles ran over it |
| NFC | works per the owner (28 Dec 2026) | on 20 Dec the HAL initialised and discovery started (`CORE_INITIALIZED`, `POST_INIT_CPLT`, `RF_DISCOVER_RSP` ok) with no tag at hand |
| KeyMint shared secret | agreed at startup (28 Dec) | AIDL TEE + StrongBox, 2 participants (hal-userspace.md § KeyMint shared secret) |
| Waydroid | PIN set and verified through the KeyMint bridge after a cold reboot (28 Dec) | `waydroid init --plan` picks the arm64-only images (994 MB download, 2.3 GB unpacked) |
| Bluetooth, GNSS, sensors, torch | works per the owner (28 Dec 2026) | `gki-hci-vhci` for Bluetooth, halium-torch-bridge for the torch |
| Suspend | untested | |

## Platform facts

Read from factory image `cp3a.261005.005` (Android 17, October 2026), the build the phone on
hand runs: fingerprint `google/tegu/tegu:17/CP3A.261005.005/16271449`, bootloader
`tegu-17.0-15819938`.

| Fact | Value |
|---|---|
| SoC / GPU | Google Tensor G4 zumapro / Mali (`mali_kbase.ko` in `vendor_dlkm`) |
| Launch layout | A13-launch: `boot` (kernel only), `init_boot` (8 MiB), `vendor_boot`, `vendor_kernel_boot` (dtb + 215 modules) |
| Stock kernel | `6.1.162-android14-11-g9dd05ae3a1de-ab16261587`, clang r487747c → KMI `android14-6.1` |
| Bootloader | its own (`tegu-17.0`), not the Pixel 9 family's ripcurrentpro |
| Panel | `google-tg4a/b/c`, 1080x2424, 60/120/30 Hz modes; the unit reports 428.6 x 424.6 dpi, a 64x145 mm tg4b/c panel → 425 ppi; `ro.sf.lcd_density` 420 |
| Cutout / corners | circle of radius 41.5 at x=540, y=86; rectangle `484 0 112 152`; corner radius 115 px (vendor framework-res overlay; the phone reports the same rectangle) |
| Modem | Shannon (`radio-tegu-g5300t`), `radioExternal` as AIDL only (`IOemSlsiRadioExternal/default`, version 202604) |
| Storage | `fstab.zumapro` names a zoned multi-device f2fs, but this unit has **no `zoned_device` partition** and a plain 117,543,358,464 B userdata |
| Console | `ttySAC0` on the stock command line; no UART reachable |
| HALs | composer HWC3 (`hwc3-service.pixel`, no `hwcomposer.*.so`); audio `android.hardware.audio.core`; BT AIDL `bcmbtlinux`; NFC `nfc-service.st` (`st21nfc.ko`); GNSS `gnss-service.pixel`; fingerprint `fingerprint-service.goodix` (`goodixfp.ko`, optical); camera provider 2.7 in the `com.google.pixel.camera.hal` APEX; eSIM (`non_removable_euicc_slots` 0) |

## Kernel

Tier A, and nothing to build: the kernel is `linux-halium-gki_6.1.bb`'s, the one bluejay,
panther and tokay use (kernel-build.md § One kernel per KMI). Checked rather than assumed
(kmi-crc-matching.md): all 330 distinct stock modules (215 in `vendor_kernel_boot`, 61 in
`vendor_dlkm`, 59 in `system_dlkm`) plus our `hci_vhci.ko` resolve against our
`Module.symvers` with 0 CRC mismatches and 0 unresolved symbols over 19,821 symbol uses.

`tegu.conf` sets `GKI_BOOTIMG = "1"` and `PREFERRED_VERSION_linux-halium-gki = "6.1%"`;
`linux-halium-gki` 6.1 and `gki-hci-vhci` list tegu in `COMPATIBLE_MACHINE`. Stock
`system_dlkm` has `bluetooth.ko` and `rfkill.ko` but no `hci_vhci.ko`, so without
`gki-hci-vhci` there is no `/dev/vhci` for bluebinder.

## Boot image

Layout class: boot-images.md § Class 3 — A13-launch GKI, as panther.

| Stock image | Content |
|---|---|
| `boot.img` (64 MiB) | header v4, kernel only, 16,637,222 B, ramdisk size 0, empty command line |
| `init_boot.img` (8 MiB) | kernel 0, ramdisk 2,690,135 B |
| `vendor_kernel_boot` | dtb (1,547,478 B) and 215 modules |
| `vendor_boot` | first-stage ramdisk, plus a `16K` fragment for the 16 KiB-page kernel, which LuneOS does not use |

`ANDROID_BOOTIMG_HEADER_VERSION = "4"`, `ANDROID_BOOTIMG_INIT_BOOT = "1"`,
`ANDROID_BOOTIMG_CMDLINE = ""`: the command line comes from stock `vendor_boot`, and what
LuneOS needs is in `CONFIG_CMDLINE`. `vendor_boot` and `vendor_kernel_boot` stay stock and
the bootloader merges them underneath our ramdisk, so `/lib/modules` is there for the
initramfs loader. Output: `boot-tegu-luneos.img`, `init_boot-tegu-luneos.img` and the
`-debug` variant.

## Vendor and GSI

Android 17 vendor, no VNDK; the shared GSI, 16.0 on the first boots (19 Dec) and 17.0 from the
build of the day before `20261220-1`. What the first boots needed, in the order it was met:

- **Mali.** The same `gpu_dvfs_kctx_init` bug as bluejay and panther; `mount-android.sh`
  patches the `vendor_dlkm` module by sha256 (`.text 0x6ec80`, file offset `0xadaf8`;
  graphics.md § Mali in a pid namespace).
- **Vendor-first libraries.** 52 vendor ELF files (`libGLES_mali.so`, `mapper.pixel.so`, the
  allocator) need symbols the Halium 16 GSI's `libc++.so` and `libdmabufheap.so` lack:
  `deviceinfo_hybris_vendor_first="libc++.so libdmabufheap.so"`, without which the
  compositor cannot start. Under the 17.0 GSI 8 files of this vendor build still need the
  vendor's `libdmabufheap.so` (counted for tokay, whose vendor is the same build).
- **Properties nothing set.** The health HAL waited for `bpf.progs_loaded`, and audio and
  sensors for health; Trusty's storage proxy waited for `ro.fstype.data`, and fingerprint
  for Trusty. Fixed generically with `prop.halium`, with vold's checkpoint committed by
  `wait-for-android.sh` (hal-userspace.md § Properties the vendor's HALs wait for).
- **Audio.** AIDL only; the sink and source are `sink.primary-playback` and
  `source.primary-capture`, set through `WEBOS_PCM_OUTPUT_MASTER` / `WEBOS_PCM_INPUT_MASTER`
  (audio-media.md § Audio). `pulseaudio-modules-droid` 17.0.103.
- **Camera.** Android 17's `android.info.deviceType` tag against the 16.0 GSI's
  `libcamera_metadata.so`: 0 cameras until Android 17's library was bound over it. Not
  needed on the 17.0 GSI.
- **Services.** Stubbed in `stubbed-services.d/tegu`: `vendor/bin/modem_ml_svc_sit`
  (`libneuralnetworks.so` not found, a restart every 5 s) and
  `vendor/bin/hw/android.hardware.usb.gadget-service` (SIGABRT in `UsbGadget::UsbGadget()`,
  cause not found). Stopped: `vendor.usb-gadget-hal`. Not started: the `bugreport` key chord
  service (12 bug-report zips had piled up in `/data`) and `usb_accessory_utils`.
- **Kernel-log noise from HIDL clients.** Nothing serves `/dev/hwbinder` here, so dummy-netd
  and the QTI ofono extension pinged a missing service manager once a second, about 18000
  `binder: transaction call to 0:0 failed` lines a day; and libhybris asked init for a
  property 335 times in eight minutes (`sys_prop: invalid command 2`). All three fixed
  (hal-userspace.md § Android 15 vendors are AIDL).

### Telephony

`deviceinfo_binder_ext_plugin="slsi:manufacturer=Google;model=Pixel 9a;radioExternal=aidl"`:
cp3a's ShannonIms has the same 160 `RILC_REQ`/`RILC_UNSOL` ids as panther's and tokay's, so
protocol 2, the default, but the vendor manifest has `radioExternal` only as an AIDL HAL (no
HIDL `rilExternal`). DSDS and early camping as on bluejay
(`deviceinfo_android_props="persist.radio.multisim.config=dsds
persist.vendor.ril.camp_on_earlier=1"`; cp3a's product partition sets both, and LuneOS does
not ship that partition). Needs ofono-binder-plugin r43 or later. VoWiFi in modem mode
(`deviceinfo_vowifi_modem="true"`, the vendor's `wfc-pkt-router`).

The initial-attach work was tested here (meta-webos-ports c9c29124e to dba1ac224): oFono keeps
an `ia` context for a network that attaches with an APN other than its internet one, and the
plugin gives the modem that APN. With Odido, whose attach APN is its internet APN, nothing
changes; with a test database faking an empty and an IMS attach APN the modem attached on
LTE, IMS registered and data passed after a radio cycle.

### Fingerprint and NFC

- Optical Goodix sensor, lit through `com.google.hardware.pixel.display`.
  `deviceinfo_force_hwc2` is **not** set: the vendor has no `hwcomposer.*.so` for the
  compositor to load in-process, which is what took the display service away on bluejay. If
  enrolment ever times out on `setLhbmState`, try it first.
- NFC polls only NFC-A and NFC-B (luneos-device-config r72).

## Yocto

Layer `meta-google`, `MACHINE=tegu` (yocto.md § GKI device machines):

```
MACHINE=tegu bitbake initramfs-android-image    # the Halium initramfs
MACHINE=tegu bitbake luneos-bootimg-gki         # boot, init_boot, debug image
```

`MACHINE_FEATURES` add `nfc fingerprint esim camera-rear camera-front`;
`MACHINE_EXTRA_RRECOMMENDS` are `luneos-vowifi` and `gki-hci-vhci`. Headers follow
`HALIUM_GSI_HEADERS_VERSION`. The stub list rides in meta-google's `android-system`
bbappend for `halium-arm64` and `tegu` alike, and the adaptation is
`luneos-device-config`'s `adaptations/tegu/deviceinfo`.

The comments at the top of `tegu.conf` and of that deviceinfo still say nothing has run LuneOS
on a Pixel 9a; they date from the day the machine was added (19 Dec) and the later commits say
otherwise.

## Install

Pure fastboot, panther's flow (installing.md § Flash steps per layout class):
`luneos-dev-fastboot-package` flashes a vbmeta with verification off, `boot` and `init_boot`
on the active slot only (`FASTBOOT_BOOT_PARTITIONS = "boot"`), then a single ext4 userdata
image holding `rootfs.img` and the GSI as `android-rootfs.img`. That image fits because this
unit has no zoned partition; a Pixel 9a that has one is untested. Anti-rollback applies as on
every Pixel (installing.md § Anti-rollback): the analysis is for `cp3a.261005.005`.

## Open issues

- Suspend is untested.
- Why the USB gadget HAL aborts was not found out; it is stubbed.
- `MACHINE_DISPLAY_PPI = "425"` is arithmetic, unverified under LuneOS.
- The retry path of biomd's shared-secret agreement has not been seen to run; the first call
  succeeded here.
- A very short touch used to leave the sensor lit for three seconds; fixed in
  webos-fingerprint-adapter (meta-webos-ports 85ef661f8), built, not installed on that date.

## Sources

- https://developers.google.com/android/images (factory image `tegu-cp3a.261005.005`)
- meta-smartphone 5d41adedd (the machine), 8136df403, 3bce1b87f, e54dc29db, be53d3625
- meta-webos-ports `adaptations/tegu/deviceinfo`
