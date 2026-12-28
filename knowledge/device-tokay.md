# Device: tokay (Google Pixel 9, Google Tensor G4 zumapro)

Google Pixel 9 (`tokay`), Tensor G4 zumapro, GKI Tier A on the shared android14-6.1 kernel: built and verified host-side against cp3a.261005.005, tegu's vendor build; never run on hardware.

The Pixel 9a's sibling (device-tegu.md): the same Android 17 factory build number, the same kernel, the same stub list, and so the closest thing to a tested configuration a never-booted machine can have. Read device-tegu.md for everything the vendor needed; this file is what differs and what is still only assumed.

## Status (as of 28 Dec 2026)

| Area | State | Notes |
|---|---|---|
| Kernel, modules | verified host-side | 340 stock modules + our `hci_vhci.ko`, 20,413 symbol uses, 0 CRC mismatches, 0 unresolved |
| Boot images, machine, adaptation | written from the factory image | nothing has run on a Pixel 9 |
| Everything else | untested | configured as on tegu |

One observation from a Pixel 9 exists: the palm-policy crash on a reconfiguring audio source
took all sound away until reboot there (audio-media.md § Audio), so a Pixel 9 has run LuneOS
at least that far; the machine files have not been updated to say so.

## Platform facts

Read from factory image `cp3a.261005.005` (Android 17, sha256 `e44505ee…c368b5`) on 20 Dec
2026: `google/tokay/tokay:17/CP3A.261005.005/16271449`, bootloader
`ripcurrentpro-17.0-15819938`. Until 20 Dec the port followed `bp3a.251105.015` (Android 16);
a phone on cp3a may not be allowed back to it (anti-rollback, not checked).

| Fact | Value |
|---|---|
| Stock kernel | `6.1.162-android14-11-g9dd05ae3a1de-ab16261587`, clang r487747c (bp3a: `6.1.134-android14-11-g66e758f7d0c0-ab13748739`) |
| Storage | UFS at `13200000.ufs`; `fstab.zumapro` names a zoned multi-device f2fs with an ext4 fallback line. A Pixel 9 checked over fastboot on 13 Dec had no `zoned_device` and a plain 117,543,358,464 B userdata |
| Panel | `google-tk4c`, 1080x2424 at 60 and 120 Hz, 65x146 mm → 422 ppi; `ro.sf.lcd_density` 420 |
| Cutout / corners | rectangle `484 0 110 173`, corner radius 132 px (vendor overlay) |
| Modem | Shannon (`radio-tokay-g5400c`); `radioExternal` is **HIDL** `@1.1 IOemSlsiRadioExternal/rilExternal` on cp3a too, where tegu's is AIDL only; the radio HAL itself is AIDL, two slots |
| Fingerprint | ultrasonic (`qfp-daemon`), where tegu's is optical Goodix |
| Boot images | as tegu's, except `vendor_kernel_boot`: dtb 3,091,150 B and 216 modules |

## Kernel

`linux-halium-gki_6.1.bb`, unchanged (kernel-build.md § One kernel per KMI). Module counts on
cp3a: 216 in `vendor_kernel_boot`, 66 in `vendor_dlkm`, 59 in `system_dlkm`. bp3a's 340
(218 + 69 + 59) resolved as cleanly.

## Boot image

Class 3, as tegu and panther (boot-images.md § Class 3 — A13-launch GKI): header v4,
`ANDROID_BOOTIMG_INIT_BOOT = "1"`, empty command line.

## Vendor and GSI

As tegu, with these differences:

- **Mali.** On cp3a `mali_kbase.ko` is in `vendor_dlkm` and byte for byte tegu's, which
  `mount-android.sh` patches. On bp3a it is in `vendor_kernel_boot` only, so the initramfs
  patches it; that entry stays for a phone still on bp3a (graphics.md § Mali in a pid
  namespace).
- **Vendor-first libraries.** 52 vendor ELF files need `libc++.so`/`libdmabufheap.so`
  symbols under the Halium 16 GSI and 8 still need `libdmabufheap.so` under the 17.0 one;
  bp3a's Android 16 vendor needed none.
- **Telephony.** `deviceinfo_binder_ext_plugin="slsi:manufacturer=Google;model=Pixel 9"`,
  without `radioExternal=aidl`. DSDS, early camping and VoWiFi in modem mode as on tegu.
- **Stubs.** tegu's list (`modem_ml_svc_sit`, the USB gadget HAL): both binaries and
  services are in tokay's cp3a vendor.

## Yocto

Layer `meta-google`, `MACHINE=tokay`; `luneos-bootimg-gki` gives `boot-tokay-luneos.img`
and `init_boot-tokay-luneos.img`. Features and recommends as tegu.

## Install

Panther's fastboot flow (installing.md § Flash steps per layout class), untried. Match the
factory build on the phone first (installing.md § Anti-rollback).

## Open issues

- Nothing recorded from a Pixel 9 except the audio crash above.
- Whether a Pixel 9 with a `zoned_device` partition exists, and what the single ext4
  userdata image does on one.
- The ultrasonic fingerprint reader has not been tried with biomd.

## Sources

- https://developers.google.com/android/images (factory images `tokay-cp3a.261005.005`, `tokay-bp3a.251105.015`)
- meta-smartphone bf7fcb39c, a187ed19b; `adaptations/tokay/deviceinfo`
