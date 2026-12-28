# Device: brax3 (Brax Technologies BraX3, MT6835)

BraX3 (`brax3`), Brax's privacy phone, MediaTek MT6835, Tier A on the mgk android13-5.15 kernel: **boots LuneOS to the UI** on the iodéOS 7.9 vendor (`brax3-iode`, 11 Nov 2026).

The first android13-5.15 MediaTek port and the first MediaTek device with an
`init_boot` partition. It produced two corrections to the MT6789 method — BTF on,
and **`SYSVIPC` poisons, `USER_NS` is clean** (soc-mediatek.md § Kernel). Same
`meta-zinwa` shape otherwise: device tree kernel, stock vendor modules, boot images only.

## Status (as of 17 Nov 2026)

The owner calls the BraX3 working (17 Nov 2026). *owner* = confirmed by the owner
on the phone; *log* = seen in the phone's logs only; *built* = not run on the phone.

| Area | State | Notes |
|---|---|---|
| Kernel | **boots** (`brax3-iode`) | `uname -r` `5.15.211-android13-8-g63db33e5daa0`, the iodéOS 7.9 string |
| Boot images | normal `boot.img` + `init_boot` (log, 16 Nov) | `boot-debug.img` cannot work here: lk takes the ramdisk from `init_boot` only (§ Open issues) |
| Boot time | 40 s, was 76 s (log, 13 Nov) | composer3 check, mem-sleep, wlan fixes |
| Install | done; a second unit (iodéOS 7.3) bootlooped first, then booted (16 Nov) | cause of its bootloop not found |
| UI, Wi-Fi, audio, battery, brightness, flashlight | work (owner, 11 Nov) | audio HAL `/dev/ccci_aud` loop fixed (meta-webos-ports c7f90204c, vendor `ueventd.rc`) |
| Bluetooth | works (owner) | hands-free with a headset on a phonesim call (13 Nov) |
| Camera | works (owner, 11 Nov) | |
| Light sensor | dims and brightens (log, 17 Nov) | needs luna-displaymanager PR #15 (lux from QLightSensor, held every 250 ms), not yet in an image; `deviceinfo_als_calibration` unset |
| Rounded corners, notch | work (owner) | |
| eSIM | works (owner + log, 14-15 Nov) | profile downloaded, slot 2 registered; enable/disable needs a card reset (ofono 6b5bf59dc, 0ac89b31c; ofono-binder-plugin 52d6f2031) |
| Physical SIM, real calls, SMS, mobile data | no evidence | only phonesim calls tested |
| Fingerprint | enrols (owner, 11 Nov) | the cause was libgbinder (NULL buffers given offsets); unlock with a finger not checked |
| Waydroid | works, software rendering (owner, 12 Nov) | ANGLE on llvmpipe; Mali would need Android 16 Halium vendor images |
| Suspend | works (owner, overnight test) | 16 Nov: 0 suspends in 2 days from `bt_drv` wakeups, fixed by meta-smartphone 8928dbecd (vhci) |
| Recovery | key combination works (17 Nov) | § Recovery |
| GPS, NFC, haptics (LunaHaptics) | not checked | |

## Platform facts

From Brax's own sources on git.os-source.co: the BaseOS device tree
(`Brax3_BaseOs/android_device_brax_brax3`, `baseos-1.0`), its kernel tree and
prebuilts (`android_kernel_mt6835`, `android_device_brax_brax3-kernel`), the
Iode trees (`Brax3_IodeOs/*`) and the UBports port (`Brax3_UbuntuTouchOs/*`).

| Fact | Value |
|---|---|
| Codename | `ro.product.vendor.device` = **`BraX3`** on iodéOS 6.x but **`brax3`** on 7.x (both measured), while `ro.lineage.device` = `brax3` and BaseOS sets `PRODUCT_DEVICE := brax3`; the adaptation is `adaptations/BraX3` + a `brax3` symlink. Board `k6835v1_64`. The UBports port calls it `prithvi` |
| SoC / GPU | MediaTek Dimensity 6300 = **MT6835**, Mali r38p1 (`mali_kbase_mt6835.ko`, built out of tree from BaseOS's `vendor/mediatek/kernel_modules`, not from the kernel tree) |
| CPU | arm64 only (no 32-bit ABI in BaseOS), cortex-a55 variant, armv8.2-a+dotprod |
| Panel | 720x1612, 67.93 x 152.09 mm (6.56", 269 ppi) in all four panel drivers shipped: huayin ft8057s, huike/huashi ili9883, truly td4160c (90 Hz). LineageOS density 280 |
| Touch | FocalTech ft8057s (`focaltech_ft8057s.ko`) or ilitek_v3 by panel; the surveyed unit has `ILITEK_TDDI` (0–719 x 0–1611) |
| Keys | `mtk-pmic-keys`, `mtk-kpd` |
| RAM / storage | 8 GB LPDDR4X, 256 GB (Brax spec page; the homepage says 6 GB), microSD. **Storage type is ambiguous:** the spec page says "UFS class", BaseOS's BoardConfig speaks of "every qualified brax3 eMMC part", and Brax's SP Flash package ships both `preloader_emmc.img` and `preloader_ufs.img` — assume batches differ. vendor_boot carries both `mtk-mmc.ko` and `ufs-mediatek-mod.ko`, so the initramfs handles either. userdata ~222 GiB, f2fs in BaseOS |
| Cameras | rear 50 MP ov50k40 (AF) + 2 MP macro BF2257, front 5 MP GC05A2 (Brax spec page) |
| Battery | 5000 mAh, 10 W USB-C (USB 2.0) |
| Sensors | light, proximity, accelerometer, magnetometer; **no gyroscope**; side-mounted capacitive fingerprint |
| SIM | one nano-SIM + eSIM |
| Other hardware | NFC (`sec-nfc`), FocalTech SPI fingerprint, connac1x Wi-Fi/BT (`ro.vendor.bt.platform=connac1x`), dual SIM with AIDL radio (UBports `ofono/binder.d/mtk.conf`: `InterfaceType = aidl`, `/ril_0`, `/ril_1`) |
| OSes | ships with **iodéOS**: v7.9 = LineageOS 23.2 on `android-16.0.0_r4` (`Brax3_IodeOs/manifests_android`; the community OS table still says Android 15). **BaseOS** 1.0 = LineageOS 23.2 on the same tag. **LunarOS** = an Android 14 BSP by lunr, which Brax's UT guide requires installed first. Ubuntu Touch 24.04 (Halium 13). BraxOS "coming soon" |
| Vendor | BaseOS: Android 16, `BOARD_VNDK_VERSION := current`, `BOARD_SHIPPING_API_LEVEL := 33` → no VNDK snapshot needed |
| Partitions | A/B, dynamic (`super` 9 GiB), `boot` 64 MiB, `init_boot` 8 MiB, `vendor_boot` 64 MiB, `dtbo` 8 MiB |
| AVB | enabled; public builds without Brax's keys use test keys and vbmeta `--flags 3` |

## Kernel

- **Tree:** `git.os-source.co/Brax3_BaseOs/android_kernel_mt6835`, branch
  `baseos-1.0`, SRCREV `815b9e54f14ede5c702869dff1f0ddcebba4476b` (one squashed
  commit, 5.15.209), recipe `linux-brax-brax3_git.bb` in `meta-smartphone/meta-brax`.
  Config: `brax3_defconfig` alone — a full generated config, not a fragment
  chain. Against `extract-ikconfig` of the shipped BaseOS kernel it differs only
  in LTO mode, `LOCALVERSION`/`_AUTO`, `MODULE_SCMVERSION` and `PAHOLE_VERSION`.
- **Toolchain:** clang **r450784e** ("Android (8508608, based on r450784e) clang
  version 14.0.7"), the stock kernel's own string and `CLANG_VERSION` in
  `build.config.constants`; `GKI_CLANG_DIR:brax3`. The Halium 14.0 tree's
  `prebuilts/clang/host/linux-x86` has it.
- **pahole is required** (kmi-crc-matching.md § Step 5). Stock sets `DEBUG_INFO_BTF`
  and `DEBUG_INFO_BTF_MODULES`; without `pahole` the build scored **774/774 failing**,
  `module_layout` included (0x4ccd63ed vs stock 0x0222dd63).
  The recipe `DEPENDS` on `pahole-native` (meta-oe 1.31; stock used 1.25 —
  `PAHOLE_VERSION` feeds no struct, measured 0/774) and fails `do_configure` if
  `DEBUG_INFO_BTF_MODULES` is missing.
- **Vermagic:** `5.15.209-android13-8-gdd511ad2a748`, set by `vermagic.cfg`
  (soc-mediatek.md § Kernel). Storage (`mtk-mmc.ko`, `ufs-mediatek-mod.ko`) and USB
  (`mtu3.ko`) are vendor_boot modules loaded by busybox `insmod`.
- **The bisect** (kmi-crc-check.py, BaseOS = 177 vendor_boot + 597 vendor_dlkm,
  Iode = 377):

  | Kernel | BaseOS | Iode |
  |---|---|---|
  | baseline, no pahole (BTF dropped) | 774 fail | 377 fail |
  | baseline with pahole | **0** | **0** |
  | + LuneOS fragment (shipped) | **0** | **0** |
  | + `SYSVIPC`, `SYSVIPC_SYSCTL`, `IPC_NS` | 774 fail | 377 fail |
  | + `USER_NS` | 0 | 0 |

  **KMI-poison on MediaTek mgk android13-5.15 / MT6835: `CONFIG_SYSVIPC`.**
  `USER_NS` is clean but stays off like every other port. `NET_L3_MASTER_DEV` is
  **=y in stock** and must stay on (kernel-config.md § Poison options: per KMI, and
  drift is a max). UBports' `halium.config` for
  this kernel sets SYSVIPC and USER_NS (plus AppArmor, squashfs, USB-ethernet)
  — not a reference.
- **Fragment:** q25's sections 1–2 unchanged (systemd/udev, VT, usermode
  helper, uevent helper, bluez/vhci, Waydroid binders, netfilter/PPP/L2TP), all
  stock-off except `VETH`, `PPP`, `L2TP`, `BT_RFCOMM`, `BT_HIDP`, which stock
  already has. `CONFIG_CMDLINE` = stock + `cgroup.memory=nokmem console=tty0` +
  the cgroup-v1 pair; no `selinux=0` (kernel-config.md § selinux=0). Every
  fragment line verified present in the resulting `.config`.
- **Iode vs BaseOS — two machines, one kernel tree:** the two module sets share
  3,832 imported symbols with **0 CRC differences** and the same
  `module_layout` — one KMI — but report different releases (BaseOS
  `5.15.209-android13-8-gdd511ad2a748`, iodéOS `5.15.211-android13-8-g63db33e5daa0`).
  `SUBLEVEL=211` on the make line gives Iode's exact string (soc-mediatek.md
  § Kernel). So
  `MACHINE=brax3` builds for BaseOS and `MACHINE=brax3-iode` for iodéOS
  (`BRAX3_VENDOR`, `vermagic-<vendor>.cfg`); `do_deploy` fails if
  `kernel.release` differs from the vendor's. The `.211` is only a label: Iode
  publishes no kernel source.
- **`MODULE_SIG_PROTECT` stays at the stock `=y`.** The general rule to turn it
  off on a rebuilt GKI does not apply to this tree: its protected and exported
  symbol lists are empty, and with the option on `module_sig_check()` lets
  unsigned modules load, which every stock module is
  (kmi-crc-matching.md § A failure class invisible to CRC checks).
- **Mali (Waydroid):** the stock r38p1 driver has the `find_get_pid(kctx->tgid)`
  pid-namespace bug (graphics.md § Mali in a pid namespace). The recipe also fetches
  `Brax3_BaseOs/android_vendor_mediatek_kernel_modules` (`baseos-1.0`, SRCREV
  `724de3483929a68439d15a9815f2c53783058f98`), applies `0001-mali-r38p1-*`, builds
  `gpu/mt6835/mali_valhall/mali-r38p1/drivers/gpu/arm/midgard` with `M=` and the
  vendor's arguments (`MTK_PLATFORM_VERSION=mt6835`,
  `LOCAL_MTK_GPU_VERSION=mali_valhall_r38p1_mt6835`, `BUILD_RULE=OOT`), and ships it as
  `linux-brax-brax3-vendor-dlkm-override`. Against both vendors' stock `.ko`: all 397
  imported and 134 exported CRCs identical, same `depends=`; the iodéOS and BaseOS
  binaries share one interface and differ only in vermagic, which each machine's
  kernel supplies.
- **v4l2loopback** is wanted but not built. The shared `v4l2loopback` recipe
  (`inherit module`, `DEPENDS = "virtual/kernel"`) cannot serve a GKI machine, whose
  `virtual/kernel` is `linux-dummy`, and the `vendor_dlkm-override` directory ignores
  modules the vendor does not ship. It needs building in the kernel recipe like Mali,
  plus a rootfs path that `systemd-modules-load` reads.

## Boot image

Header **v4** with **init_boot** (`ANDROID_BOOTIMG_INIT_BOOT = "1"`):
`boot` holds the kernel alone, `init_boot` the LuneOS ramdisk, LZ4 **legacy**
(`GKI_RAMDISK_COMPRESSION = "lz4-legacy"`). Confirmed against the UBports
images, which boot: `boot.img` v4, kernel 19,297,307 B (gzip), ramdisk 0,
os_version 13.0.0/2023-05; `init_boot.img` v4, ramdisk 6,280,221 B, magic
`02 21 4c 18`. BaseOS uses `Image.lz4`, so does LuneOS (`GKI_KERNEL_IMAGE_NAME`).

- Sizes (26 Oct 2026): `boot` 22,679,552 B (64 MiB partition); `init_boot`
  8,015,872 B against an **8 MiB** partition — ~364 KiB headroom, the binding
  constraint on the initramfs (UBports' is 6.3 MB); debug image 30,691,328 B.
- Host build trap: native headers via `-idirafter` (kmi-crc-matching.md § Step 5).
- No stock boot.img is published, so `ANDROID_BOOTIMG_OS_VERSION` is **unset**
  (0): read the flashed `boot_a` header first.
- Cmdline: the 20 `?` padding, carried defensively; MT6835 unmeasured
  (soc-mediatek.md § Boot chain: preloader and lk). BaseOS's `bootopt=64S3,32N2,64N2`
  lives in vendor_boot, which stays stock.
- The debug image is kernel + ramdisk in `boot` (gki_bootimg.bbclass), but lk
  takes the ramdisk from `init_boot` and ignores the one in `boot` (16 Nov 2026),
  so it does not work here. A debug ramdisk goes in `init_boot`, as legacy lz4.

### Recovery (17 Nov 2026)

How it works and why our ramdisk broke it: boot-images.md § Recovery on a GKI device.
The BraX3 specifics:

- **Where recovery lives:** iodéOS 7.9's `vendor_boot` (v4) has one PLATFORM
  fragment, about 29.7 MB LZ4 legacy, that carries all of recovery. `boot.img` is
  the kernel only, and `init_boot.img` holds the generic ramdisk. LuneOS leaves
  vendor_boot stock (both slots match the 7.9 package byte for byte).
- **How lk signals the boot:** a normal boot has `androidboot.force_normal_boot =
  "1"` in `/proc/bootconfig`, among 11 `androidboot.*` values. The cmdline carries
  none.
- **Installing from it (18 Nov 2026):** `luneos-dev-recovery-package`, signed, by `adb
  sideload` (installing.md § Signed recovery package). Measured on this phone: signature
  accepted, about 3 minutes to write and check, `boot_a`, `init_boot_a` and `vbmeta_a`
  match the package, LuneOS boots, `userdata` grows to 218.6 GB.
- **Entering recovery:** hold **Volume Up** and press **Power** at power-on. lk logs
  `kpd_hw_recovery_key = 17`, the same hardware key as `kpd_hw_rstkey`, whose
  software code is 115 (`KEY_VOLUMEUP`).
- **Leaving it:** iodéOS recovery's **Reboot system now** returns to LuneOS. Before `init.sh` learned to hand over (meta-android
  `initramfs-scripts-halium`, 17 Nov 2026), the key combination booted LuneOS.
- **A reboot to recovery from LuneOS does not work.** lk ignored both requests:
  - The kernel's `reboot(..., "recovery")`: the device tree's reboot-mode node puts
    `mode-recovery = 2` at watchdog offset 0x24 under mask 0xf. lk then logged
    `NONRST_REG2: 0x2C002000` with the low nibble 0, and `lk boot mode = 0`.
  - `boot-recovery` written to `misc`'s command field: lk neither acted on it nor
    cleared it.
  - Stock recovery's fstab lists both `/para` and `/misc`; `para` is untried.
- **lk's own log** of the current boot is `/proc/pl_lk`; look for `lk boot mode`,
  `BOOT_REASON` and the `[RGU]` registers.

## Vendor and GSI

BaseOS vendor = Android 16 (LineageOS 23.2) → Halium 16.0 `halium_arm64`,
nothing to convert, no VNDK snapshot. Tier 1 keys carried over from the MediaTek
ports with evidence from the UBports port: `deviceinfo_force_hwc2="1"`
(`MIR_ANDROID_FORCE_HWC2=1`), `deviceinfo_audio_sample_rate="48000"` (their
`module-droid-card rate=48000`). Not carried: `hybris_prefer_vndk` and the
connac1x bluebinder mask (try first if hci0 fails) (soc-mediatek.md § Userspace and
vendor keys).

## Yocto

Layer `meta-smartphone/meta-brax`, `MACHINE=brax3` (BaseOS) or `brax3-iode`. The
install is `luneos-dev-fastboot-package` built for that machine, so its rootfs
carries the machine's packages (the Mali override); a separate `MACHINE=halium-arm64`
rootfs would not (kernel-modules.md § The vendor_dlkm set).

| File | Role |
|---|---|
| `conf/machine/include/brax3.inc` | shared: boot images only; `GKI_BOOTIMG`, `linux-brax-brax3`, `Image.lz4`, v4 + init_boot, lz4-legacy |
| `conf/machine/brax3.conf`, `brax3-iode.conf` | `BRAX3_VENDOR = baseos / iode`; iode adds `MACHINEOVERRIDES =. "brax3:"` |
| `recipes-kernel/linux/linux-brax-brax3_git.bb` + `files/luneos.cfg`, `vermagic-{baseos,iode}.cfg` | the kernel; `DEPENDS += pahole-native`; native headers via `-idirafter` |
| same recipe + `files/0001-mali-r38p1-*.patch` | the Mali override (`${PN}-vendor-dlkm-override`), added in `brax3.inc` via `MACHINE_EXTRA_RRECOMMENDS` |
| `recipes-core/luneos-device-config/.../brax3-deviceinfo` | Tier 1: key devices, hwc2, 48 kHz |

```sh
MACHINE=brax3 bitbake luneos-dev-fastboot-package        # BaseOS vendor
MACHINE=brax3-iode bitbake luneos-dev-fastboot-package   # iodéOS vendor
```

The zip holds `boot.img`, `boot-debug.img`, `init_boot.img`, `vbmeta.img`,
`userdata.img` and `flash.sh`. **`init_boot` support was missing from the shared
fastboot package**: it shipped and flashed `boot` alone, which on this layout would
have left the stock `init_boot`, so our kernel would have started Android's generic
ramdisk. `FASTBOOT_INIT_BOOT_IMAGE` (meta-webos-ports `luneos-fastboot-package.inc`,
default from meta-android's `meta-android-halium.inc` when `ANDROID_BOOTIMG_INIT_BOOT
= "1"`) now copies it and flashes `init_<partition>` beside every boot partition.

## Install

Done on the first unit (11 Nov 2026); what happened follows the original plan.
Pick the machine by the vendor on the phone (`uname -r` under
Android says which). Unlock (Brax's guide):
`fastboot flashing unlock` then `fastboot flashing unlock_critical`, each
confirmed with Volume Up within 3 s; Brax warns a MediaTek firmware bug then
breaks OTA, so updates go by SP Flash Tool. Their UT install flashes `boot_a/_b`
and `init_boot_a/_b` from the bootloader after `fastboot --set-active=a`, and
needs platform-tools ≥ 35.0.2. Users report bricks from flashing the iodéOS SP
Flash preloader (≤ 7.6) onto newer batches (DRAM init fails): **never flash a
preloader**; back up with mtkclient first. Brax publishes an SP
Flash Tool package for Iode (`Brax3_IodeOs/brax3_spflash_vendor`: scatter,
preloader, modem) but no boot images. Planned flow: q25's (installing.md § Flash
steps per layout class), with `init_boot` flashed beside `boot` on the inactive slot.

### What happened on the first unit

1. **Update first.** The unit was on 6.3; iodéOS's updater offered nothing past
   7.2, so 7.3 was installed from its OTA zip and 7.3 then updated itself to 7.9.
   After the update `uname -r` was `5.15.211-android13-8-g63db33e5daa0`, the
   `brax3-iode` release. Updates are **virtual A/B**: the new build lands on the
   other slot and is merged on its first boot.
2. **Unlocking straight after the OTA left the other slot unbootable.** The unlock
   wipes userdata *and `/metadata`*, where virtual A/B keeps the snapshot state of an
   update that has not been merged yet. Every boot of slot b then failed:
   - lk came up, the kernel panicked;
   - `expdb` showed `BOOT_REASON 4`;
   - `misc` held `boot-recovery`.

   Stock images looped exactly like ours, which is what cleared our kernel, vbmeta,
   footers and `os_version`, all of which were tested first.
   **Rule: after an OTA, boot the updated slot once more** (so the merge
   completes) before unlocking.
3. **Recovery was a full restore of Brax's 7.9 package to slot a** over fastboot:
   firmware partitions, `vbmeta_a` with verification disabled, `vbmeta_system` and
   `vbmeta_vendor`, and `super`. On top of that went our `boot_a` (debug image),
   `init_boot_a` and `userdata`, with `misc` zeroed. LuneOS then booted. The
   preloader was never touched.
4. **lk has no `fastboot boot`** (measured), so the debug image is flashed.
5. **lk does not list `init_boot`**: `fastboot flash init_boot` fails with
   "partition does not exist", but `init_boot_a`/`init_boot_b` by full name work.
   The fastboot kit's `flash.sh` now reads `current-slot` and writes
   `init_boot_$SLOT` (meta-webos-ports `a0998c822`).
6. **mtkclient** needs `--stock --loader DA_BR.bin`, the DA from Brax's SP Flash
   zip; without `--stock` the patched DA extensions fail. Peeking memory after the
   handshake hung.
7. **First boot: adb is unauthorized** until the prompt is accepted in the UI
   (LuneOS's adb hardening), so nothing can be read before the UI comes up.

## First LuneOS boot (11 Nov 2026)

`MACHINE=brax3-iode`, iodéOS 7.9 vendor. The fixes, with their commits
(meta-smartphone unless marked; all local on `herrie/security-integration-v2`):

| Subsystem | Problem | Fix |
|---|---|---|
| Bluetooth | `hciconfig hci0 up` fails: the connac1x controller rejects Read Synchronization Train Parameters (0x0077), which it advertises (btmon) | `deviceinfo_bluebinder_ext_features_page_2_mask="0x0400000000000000"`, the mp01/q25 value (`a747e2c0`; connectivity.md § Finding a controller quirk with btmon) |
| Light sensor | `ls98xx_als` is in the sensors HAL list only; `50-luna-platform` wrote `EnableALS=false` | `deviceinfo_has_als="true"` (meta-smartphone `776d62a68`); sensorfw's hybris ALS adaptor serves it, as on q25 |
| Notch | — | `deviceinfo_display_cutouts="280 0 161 46"`, from `dumpsys display` (meta-smartphone `776d62a68`) |
| Rounded corners | the vendor declares none | `deviceinfo_display_corner_radii="75"`, **copied from radon at the owner's direction, not measured** (meta-smartphone `776d62a68`) |
| Camera | the gst-droid gate never opened: this vendor ships Codec2 only, no OMX, so `IOmxStore` never registers, and the camera app found no `DroidCameraFactory` | the gate opens when no VINTF manifest declares OMX (meta-webos-ports `4154e54bf`; audio-media.md § gst-droid gate). The HAL lists 3 cameras |
| USB gadget HAL | `android.hardware.usb.gadget-service.mediatek` aborts every ~5 s (no configfs setup: LuneOS owns the gadget); 348 coredumps in half an hour | stubbed via `stubbed-services.d/brax3` + a `BraX3` link (`d1aa14ec`; hal-userspace.md § Stubbing a service vs not starting it) |
| Telephony | the radio HAL is AIDL only; no modem at all | AIDL support in `40-ofono-binder` and `ofono-binder-wait.sh` (meta-webos-ports `2b0e9eb70`; connectivity.md § AIDL radio HALs); `deviceinfo_binder_technologies="gsm,umts,lte,nr"` because `ro.vendor.mtk_ps1_rat` is `N/Lf/Lt/W/G` and the modem firmware is `MOLY.NR17…` (meta-smartphone `776d62a68`) |

Telephony state: `/ril_0` and `/ril_1` are both Powered and Online, and
`ofono-binder-wait` reports both slots at once. ofono logs `Power request failed:
OPERATION_NOT_ALLOWED` once at start; the modems power up regardless. **No SIM was
inserted yet**, so registration, calls and data are untested.

### Fingerprint

FocalTech sensor, HIDL `IBiometricsFingerprint@2.1`, Trustonic TEE (Kinibi
`t-base-MTK-ARMv8-Android-400C`), AIDL KeyMint 2.0 (`keymint@2.0-service.trustonic`),
HIDL `gatekeeper@1.0` (`gatekeeper.trustonic.so`). The sensor, the HAL and biomd all
work. **Enrolment fails before the finger is read:** biomd needs a Gatekeeper password
handle first, and Gatekeeper `enroll` returns `code -1` (general failure) with no data,
for any uid. A direct HIDL call reproduces it without the UI.

Ruled out:
- **The shared-secret agreement.** `fake_crypt` (hal-userspace.md § KeyMint shared
  secret) speaks Keymaster 4 HIDL only and exits 1 here. A libgbinder tool doing the
  AIDL `ISharedSecret` agreement completes (32-byte sharing check), but Gatekeeper
  still fails, also after restarting `vendor.gatekeeper-1-0`.
- **Storage access.** The Gatekeeper HAL writes
  `/mnt/vendor/persist/mcRegistry/failure_records.dat` fine. The TA's
  `TEE_StartPersistentObjectEnumerator failed: 0xffff0008` is ITEM_NOT_FOUND, normal
  on first use.
- **The flash.** Brax's package has no persist image, so the restore did not reset
  persist.

Lead, not yet followed: `mcDriverDaemon` logs `TeeEndorsementInstaller: Endorsement
token not found`, persist `mcRegistry` holds no AuthToken, and
`/data/vendor/mcRegistry/TbStorage/Store_0.tf` never changes after the container
starts. It is unknown whether Gatekeeper works on this unit under iodéOS at all. The
test: boot iodéOS on slot a after wiping userdata, set a PIN, then return to LuneOS
and see whether persist gained the token.

## The first unit (survey, 11 Nov 2026)

`adb`, stock firmware, no root. The phone ran **iodéOS 6.3** (LineageOS 22,
**Android 15**, `ro.lineage.version` `6.3-20250526-brax3`, `ro.board.api_level`
202404), kernel **`5.15.148-android13-8-g21d774489385`** (built 17 Apr 2025) — neither
vendor the machines target. Its exact kernel, `boot.img` and module sets are in
`Brax3_IodeOs/device_brax_brax3-kernel` at **`79185b6`** (10 Jul 2025, "sync kernel"):
the kernel banner matches `/proc/version` byte for byte and the 184 `/vendor/lib/modules`
names match. On this firmware the second set lives in `/vendor/lib/modules`; the
`/vendor_dlkm` mount is empty. The shell cannot read the `.ko` files (SELinux), so
the repo copy is the way to check them.

- **Against our 5.15.209 kernel: 312 of 379 would fail**, though `module_layout`
  matches (0x0222dd63): scheduler and tracing CRCs moved between .148 and .209
  (`runqueues`, `sched_setscheduler`, `wake_up_process`, `trace_event_*`), and the
  modules import `__dynamic_no_printk`, which the 5.15.209 tree does not export. No
  .148 source is published, so this firmware cannot be served; the phone has to be
  updated to iodéOS 7.9 (or BaseOS) first, **before unlocking** (unlocking breaks OTA).
- Stock `boot.img` (`79185b6`): header v4, `os_version` 13.0.0 / 2025-04, header
  cmdline empty.
- Bootloader **locked** (`ro.boot.flash.locked=1`, `verifiedbootstate=green`),
  `sys.oem_unlock_allowed=1`; current slot `_a`.
- **eMMC** (`mmcblk0`) on this unit. Partitions as listed above, plus `expdb`.
- Keys `mtk-pmic-keys` (VOLUMEUP, POWER) and `mtk-kpd`; display 720x1612, density
  280, 269.2 dpi, 60/90 Hz modes.
- Radio is AIDL: `android.hardware.radio.{config,data,messaging,modem,network,sim,voice}`
  on `slot1`/`slot2` (and `imsSlot*`), `persist.vendor.radio.msimmode=dsds`.
- `ro.hardware.egl=meow`, `ro.hardware.hwcomposer=mtk_common`.
- Without root, `/proc/cmdline`, `/proc/bootconfig` and `dmesg` are denied.

## Open issues

- Physical SIM, calls on a real network, SMS, mobile data; signal strength read 0
  and the radio technology blank on the eSIM at first (14 Nov).
- Fingerprint unlock (enrolment works).
- Light sensor: luna-displaymanager PR #15 and its SRCREV bump; the
  `deviceinfo_als_calibration` reference measurement.
- Reboot to recovery from LuneOS: lk ignores the kernel's reboot reason and `misc`
  (§ Recovery). Only the key combination works.
- Slot b cannot boot: its partitions in `super` are empty, `fastboot set_active b`
  is refused.
- `boot-debug.img` is unusable: a debug ramdisk must go in `init_boot` as legacy lz4
  (zstd falls into recovery); no RNDIS (use `ecm`); no `telnetd` in busybox;
  `initrd_log_fail` would overwrite `init_boot_a`.
- Codec2 HAL `android.hardware.media.c2@1.2-mediatek-64b` killed with SIGSYS (11 Nov).
- Battery charge counter stuck at 4964000 µAh.
- Waydroid: software rendering only; the Mesa llvmpipe fix still needs its MR;
  systemui crashes 4 times at boot.
- `/proc/cmdline`: does the MT6835 lk drop 20 characters?
- GPS, NFC; haptics through LunaHaptics' nyx path; `mtk-bt-bringup.sh` does not
  recognise an AIDL Bluetooth HAL.
- v4l2loopback (§ Kernel).
- Move the kernel to `shr-distribution/linux` as `brax3/5.15.209/lune`.

## Sources

- http://opensource.braxtech.net/devices/privacy/BraX3/Specifications/1.device-specifications/
- https://opensource.braxtech.net/Technical%20Guides/guides/unlock-bootloader/
- https://opensource.braxtech.net/devices/privacy/BraX3/Supported%20OS/ubuntu-touch/3.releases/
- https://community.braxtech.net/t/brax3-supported-operating-systems/315
- https://community.braxtech.net/t/i-have-bricked-my-brand-new-brax3-phone-how-can-i-fix-it/4646

- https://git.os-source.co/Brax3_BaseOs/android_manifest (BaseOS 1.0)
- https://git.os-source.co/Brax3_BaseOs/android_device_brax_brax3
- https://git.os-source.co/Brax3_BaseOs/android_kernel_mt6835
- https://git.os-source.co/Brax3_BaseOs/android_vendor_mediatek_kernel_modules (Mali r38p1)
- https://git.os-source.co/Brax3_BaseOs/android_device_brax_brax3-kernel
- https://git.os-source.co/Brax3_IodeOs/device_brax_brax3-kernel
- https://git.os-source.co/Brax3_UbuntuTouchOs/brax3-ubports
