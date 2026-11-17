# Device: lagos (Motorola moto g06, MT6768)

Motorola moto g06 (`lagos`), MediaTek MT6768 (sold as Helio G81 / "MT6769"), Tier A on Google's own android15-6.6 GKI: runs LuneOS on hardware; the owner reported all hardware working on 17 Nov 2026.

The first android15-6.6 port, and the first MediaTek device whose stock kernel is
**Google's GKI build rather than MediaTek's mgk derivative** — so, unlike q25, mp01
and brax3, the ACK route applies and the kernel is the generic
`linux-halium-gki_6.6.bb`, not a device tree. It is also the first port whose
vendor publishes every HAL as AIDL (composer3, audio core, radio, Bluetooth,
sensors), although it still ships the legacy `hwcomposer` and `audio.primary`
libraries the MediaTek ports use.

## Status (as of 17 Nov 2026)

On 17 Nov 2026 the owner reported "All hardware now works". That blanket
statement is the only evidence for the rows marked *owner*. The newest device log
analysed is the tester's of 15 Nov 2026, so fixes from 15 Nov on are covered by the
statement, not by a log.

| Area | State | Evidence |
|---|---|---|
| Kernel, boot, container | works (hardware) | first boot 10 Nov: UI up, Android container up, 24 min without a reboot |
| Display, UI, backlight | works (hardware) | `card0-DSI-1`, `lcd-backlight`; lock and unlock work |
| Cutout | built, not checked | meta-smartphone 7b7f90ed8, `deviceinfo_display_cutouts="336 0 48 70"` |
| Touch | works (hardware) | `chipone-tddi` |
| Wi-Fi | works (hardware) | needed `CONFIG_RFKILL=y` (§ Kernel); online with the right time on 11 Nov |
| Bluetooth | `hci0` up | needed the connac1x page-2 mask; pairing not recorded |
| Modem, data, calls | works (hardware log, 14-15 Nov) | AIDL radio (ofono-binder-plugin 1.1.39); both slots registered; a 24-minute call |
| SMS | no evidence | |
| Audio | works (log, 15 Nov); owner | pulseaudio streams reach `droid-sink-primary` after the tinyxml2 fix (meta-smartphone c509a1742, meta-webos-ports 7da070b27) |
| Call audio | owner | container audio HAL stubbed (meta-smartphone 5a58950b6) against the `ccci_aud` EBUSY flood; no log since |
| FM radio | tuner path connects (log) | fmradiod retry flood fixed in fmradio 837a33c6 |
| Camera | owner | "0 camera devices" fixed in meta-webos-ports 24bee0b2e (udev generator chown from `meta_init.rc`); no log since |
| Fingerprint | works (owner, 17 Nov) | FPC1560, not Goodix; two biomd AIDL fixes, FuriLabs/biomd#2 |
| Charging, battery | works (hardware) | capacity, status and charger readings correct |
| GPS, sensors, suspend, vibrator, face unlock | no evidence | `IGnss` and sensorfwd run; nothing used or measured |
| NFC | none | no NFC HAL in the vendor manifest |

## Platform facts

Read from the stock firmware `lagos_g_user_15_VVOB35.78-188_d845b5_release-keys_CFC.1`
(an SP Flash Tool + fastboot package; scatter `MT6768_Android_scatter.txt`).

| Fact | Value |
|---|---|
| Codename | `ro.product.vendor.device=lagos`, `ro.product.vendor.name=lagos_g`, model "moto g06"; `flashall.sh` accepts product `lagos` or `lagosl` |
| SoC / GPU | MT6768 in every file name (scatter, `init.insmod.mt6768.cfg`, `hwcomposer.mt6768.so`); Mali (`mali_kbase_mt6768_r49.ko`), EGL through MediaTek's `libGLES_meow.so` (`ro.hardware.egl=meow`) |
| Panel | 720x1640, 120 Hz, 6.88" (all three panel drivers: `dsi_panel_{csot_nt36528a,tm_icnl9916x,txd_ili79505}_688_720x1640_vdo_120hz.ko`), 260 ppi; `ro.sf.lcd_density=280` |
| Touch | chipone_tddi, nt36xxx_tp, tp_ilitek — all in **vendor_dlkm**, not vendor_boot |
| Keys | `mtk-pmic-keys.ko`, `mtk-kpd.ko` (vendor_boot) |
| Storage | **eMMC** (scatter `HW_STORAGE_EMMC`, `ro.vendor.mtk_emmc_support=1`); f2fs userdata, 45 GiB |
| Connectivity | connac1x (`ro.vendor.bt.platform=connac1x`): `wmt_drv`, `wmt_chrdev_wifi`, `wlan_drv_gen4m_6768`, `bt_drv_connac1x`, `gps_drv_stp`, `fmradio_drv_mt6631` |
| Other | FPC1560 fingerprint (`ro.vendor.fp.driver=qtech-fpc1560`; the vendor also loads Goodix's `gf_tee.ko`), dual SIM; no NFC HAL in the vendor manifest although an `init.vnd_lagos.nfc.rc` ships |
| Vendor | Android 15: `ro.vendor.build.version.sdk=35`, `ro.board.api_level=202404`, `ro.board.first_api_level=30`, no `ro.vndk.version`; own `/vendor/lib64/libbase.so` |
| Partitions | A/B, dynamic (`super` 8 GiB: system, system_ext, product, vendor, vendor_dlkm, system_dlkm, odm_dlkm, all EROFS); `boot` 64 MiB, `init_boot` 8 MiB, `vendor_boot` 64 MiB, `dtbo` 8 MiB |
| AVB | vbmeta SHA256_RSA2048, flags 0; hash descriptors for `boot`, `init_boot`, `vendor_boot`, `dtbo`; chains `vbmeta_system` (2) and `vbmeta_vendor` (4) |
| Anti-rollback | `sw-version.txt` says `antirollback_version=1`; `flashall.sh` refuses older firmware on an efused device |

## Kernel

- **Stock:** `6.6.118-android15-8-g350f378eb496-ab14943902-4k`, built by kleaf on
  Google's build host with "Android (11368308, +pgo, +bolt, +lto, +mlgo, based on
  r510928) clang version 18.0.0". Commit `350f378eb496` is in ACK and first in the
  release tags `android15-6.6-2026-01_r15` onwards.
- **Recipe:** `meta-android/recipes-kernel/linux-halium-gki/linux-halium-gki_6.6.bb`,
  pinned to that exact commit, fragment in `linux-halium-gki-6.6/luneos_defconfig`,
  clang **r510928** via `GKI_CLANG_DIR:lagos` (the Halium 14.0 tree's prebuilt prints
  exactly the stock string). `gki_defconfig` reproduces the stock IKCONFIG except
  `TRIM_UNUSED_KSYMS` (a Kleaf symbol list; off, so we export a superset) and the
  host probes `CC_CAN_LINK`/`UAPI_HEADER_TEST`.
- **Modules:** vendor_boot 168 (`vendor_ramdisk00`; `01` is recovery), vendor_dlkm 194,
  system_dlkm 78 (Google's GKI modules), 11 names shared between the first two and
  byte-identical. The vendor modules report `6.6.118-android15-8-ge7b2586e571b-4k`,
  another tree than the kernel's — with `MODVERSIONS` the kernel compares only the
  part of vermagic after the release, so the release string does not have to match.
- **The measurements** (kmi-crc-check.py, all 428 modules together — vendor_dlkm
  imports from the vendor_boot set, so checking it alone shows false failures):

  | Kernel | Fails | Exported CRCs vs baseline |
  |---|---|---|
  | `gki_defconfig` at `350f378eb496` (baseline) | 1 | — |
  | + LuneOS fragment (bluejay's delta + cmdline) | 1 | **0 differ**, 50 new exports |
  | + `DEBUG_INFO_COMPRESSED_NONE`, pahole 1.23 | 1 | 0 differ |

  The one failure is `mtk_em.ko` (vendor_dlkm): it imports `calc_eff_hook`, which
  neither the stock kernel nor any stock module exports, so it fails on stock firmware
  too. **No poison in bluejay's delta on android15-6.6**; `FANOTIFY` and
  `NET_L3_MASTER_DEV` were not tried (off in stock and in the fragment).
- **Config facts:** stock has `DEBUG_INFO_BTF(_MODULES)=y`, `MODULE_SIG_PROTECT=y`
  (the fragment turns it off), `MODULE_ALLOW_BTF_MISMATCH=y`, `SYSVIPC`/`USER_NS`/
  `NET_L3_MASTER_DEV`/`UEVENT_HELPER`/`BT_HCIVHCI` off, `USB_CONFIGFS_ECM=y`,
  `CONFIG_CMDLINE_EXTEND=y`.
- **zstd DWARF breaks BTF** (kmi-crc-matching.md § Step 5): stock sets
  `DEBUG_INFO_COMPRESSED_ZSTD`, which neither Google's pahole 1.23 nor
  `pahole-native` 1.31 (through elfutils-native) can read. They report "no supported
  type information", exit 0, and leave `.BTF` empty, and the link fails much later in
  `resolve_btfids` with "load BTF from vmlinux: Invalid argument". The fragment sets
  `DEBUG_INFO_COMPRESSED_NONE` (0 CRC drift), and the unscoped
  `GKI_BUILD_TOOLS_DIR` (pahole 1.23) then works.
- **Host build:** `HOSTCFLAGS` carries `-idirafter` for the native sysroot and
  `-Wno-incompatible-pointer-types-discards-qualifiers` for libbpf against
  elfutils-native, as on 6.1.
- **Kernel release** is `6.6.118-4k-g350f378eb496`, not the stock string; nothing
  checks it (see Modules).

## Boot image

Layout class: boot-images.md § Class 3 — A13-launch GKI, on MediaTek lk.

| Stock image | Content |
|---|---|
| `boot.img` | v4, header 1584, kernel 14,645,865 B **gzip**, ramdisk 0, cmdline empty, os_version 0 (the AVB footer carries `com.android.build.boot.os_version=15`) |
| `init_boot.img` | v4, ramdisk 2,609,692 B, **LZ4 legacy**, os_version 0 |
| `vendor_boot.img` | v4, page 4096, cmdline `bootopt=64S3,32N2,64N2`, dtb 144,695 B, two ramdisks (platform 6.9 MB with the 168 modules, recovery 17.6 MB), both LZ4 legacy |

`lagos.conf`: `ANDROID_BOOTIMG_INIT_BOOT = "1"`, `GKI_KERNEL_IMAGE_NAME = "Image.gz"`
(the recipe deploys both), `GKI_RAMDISK_COMPRESSION = "lz4-legacy"`, os_version left
at 0 like stock, and q25's 20-`?` cmdline padding — whether the MT6768 lk drops
characters is unmeasured.

Built by bitbake (9 Nov 2026), all header v4 / 1584, `os_version` 0 as stock:

| File | Bytes | Content |
|---|---|---|
| `boot-lagos-luneos.img` | 14,974,976 | kernel 14,968,357 B (gzip, = deployed `Image.gz`), ramdisk 0 |
| `init_boot-lagos-luneos.img` | 4,722,688 | ramdisk LZ4 legacy, debug shell on, no android-tools; ~3.5 MiB headroom in 8 MiB |
| `boot-lagos-luneos-debug.img` | 19,693,568 | kernel + ramdisk + `enable_adb` (the kit's `try-boot` image) |

The bitbake kernel's `Module.symvers` is CRC-identical to the host build
(same 1 stock-identical failure), and `kernel-config` has every fragment line.

## Vendor and GSI

Android 15 vendor, no VNDK → Halium 16 `halium_arm64`. Every HAL in the vendor
manifest is AIDL: `graphics.composer3` V3 (`android.hardware.graphics.composer@3.3-service`
plus `hwcomposer.mt6768.so` still in `/vendor/lib64/hw`), `audio.core` V2
(`android.hardware.audio.service-aidl.mediatek`, with `audio.primary.mt6768.so` still
present), radio V3 per slot plus `mtkradioex`, `IBluetoothHci`, sensors V2, health V3,
gnss V4. Tier 1 (`lagos-deviceinfo`): key devices by name, dpi 260, pixel ratio 1.6,
`force_hwc2`, the connac1x bluebinder page-2 mask (without it `hci0` fails with
`Opcode 0x0c77 failed: -56`), and `deviceinfo_pulseaudio_vendor_libtinyxml2`, the
audio fix (pulseaudio's droid modules crashed on a tinyxml2 layout mismatch).
`hybris_prefer_vndk` was tried, measured to change nothing and dropped.
`deviceinfo_audio_sample_rate` no longer does anything.

Module loading: the vendor has the MediaTek GKI loader (`insmod_sh` with
`init.insmod.mt6768.cfg` = `modprobe|*`), which `mount-android.sh`'s default
(`VENDOR_DLKM_MODULES=none`) relies on — touch depends on it.

## Yocto

| File | Role |
|---|---|
| `meta-android/recipes-kernel/linux-halium-gki/linux-halium-gki_6.6.bb` + `linux-halium-gki-6.6/luneos_defconfig` | the android15-6.6 kernel; `LUNEOS_KERNEL_FRAGMENT = "0"` builds the baseline; `do_configure` fails if a fragment line or `DEBUG_INFO_BTF_MODULES` drops out |
| `meta-motorola/conf/machine/lagos.conf` | boot images only; `PREFERRED_VERSION_linux-halium-gki = "6.6%"` |
| `meta-motorola/recipes-core/luneos-device-config/...` | `lagos-deviceinfo`, installed as `adaptations/lagos` |
| `gki-clang.bbclass` | fetches android-clang r510928 (meta-smartphone 7bc9eabd2); `GKI_CLANG_DIR` in local.conf is no longer needed |

The work is on meta-smartphone `herrie/20261112`; e839b4ed2 is in shr `wrynose`.

```sh
MACHINE=lagos bitbake luneos-bootimg-gki
MACHINE=halium-arm64 bitbake luneos-dev-image
```

## Install

Done on hardware by a remote tester with kit revs 1-3. The kit (rev 1, 9 Nov 2026,
`~/webos/LuneOS/staging/lagos-staging/`, README there). It follows panther's
A13-launch flow on MediaTek (installing.md, soc-mediatek.md):

- vbmeta with verification off (the stock `vbmeta.img`, 8192 B, flags set to 3);
- `boot` and `init_boot` flashed to the **current slot only**;
- the rootfs as a prefilled 6 GB `userdata` image (generic halium-arm64 rootfs
  with the lagos deviceinfo added, plus the Halium 16 GSI).

The variants differ only in the boot-header command line: `enable_adb` for
debug, and `initrd_log_fail initrd_log_part=blackbox` for faillog.

Read from the stock lk (`strings lk.img`) and the firmware package:

- **Fastboot keys.** "Enable fastboot mode (only down keys are pressed)":
  Volume Down at power-on. Volume Up gives recovery.
- **Unlock.** `flashing get_unlock_ability` and `flashing unlock` exist, with
  an on-screen confirm (Volume Up = yes). `oem unlock_raw_data` also exists,
  and the string "oem key and dm_cert key are mismatch" suggests a Motorola
  code may be needed. Unverified.
- **Orange state** waits 5 s ("Your device will boot in 5 seconds"), with no
  key press needed.
- **Logs over fastboot.** `oem dump_pstore_log` (last kernel console) and
  `oem dump_pllk_log` (preloader+lk). Motorola's own `get-fastboot-log.sh` in
  the package uses both, and `conv-fastboot-log.sh` joins the
  `(bootloader) ` chunks. This is the log channel that needs no mtkclient; the
  ramoops address itself is unknown (no node in the dtb, lk sets it up at
  runtime: "pstore: addr=0x%X size=0x%X").
- **A/B retries.** lk tracks them: `getvar slot-successful:<s>`,
  `slot-retry-count:<s>`, "AB_retry_count". The kit never runs `set_active`,
  which would clear the slot-successful flag Android set.
- **`flashall.sh` runs `fastboot erase expdb`**, so dump expdb before any
  stock reflash. It flashes `_a` explicitly and runs `set_active a`.
- **Spare log partition: `blackbox`** (128 MiB at 0xfca2000, ext4, Motorola's
  logs, `formattable` in the stock fstab). `initrd_log_part` must be set:
  without it, init.sh writes the fail/progress records to
  `init_boot_a`/`init_boot_b`, which on lagos hold the initramfs.

Other rules: whether `fastboot boot` works is unmeasured (the kit's
`try-boot.sh` asks). Never flash the package's preloader. Respect
`antirollback_version=1`: never flash older firmware.

### Initramfs debug shell on a GKI 6.6 device

- **No RNDIS.** android15-6.6 GKI has `CONFIG_USB_CONFIGFS_RNDIS` unset.
  Motorola's `mtk_usb_f_rndis.ko` registers `mtk_rndis` and sits in
  vendor_dlkm. With init.sh's default `USB_FUNCTIONS="rndis"`, no function is
  created and nothing enumerates. The lagos `machine.conf` sets
  `USB_FUNCTIONS="ecm acm"`: ECM gives telnet on 192.168.2.15 from Linux/macOS,
  and ACM gives a getty on ttyGS0, which Windows reaches through its inbox
  serial driver. NETCONSOLE is off in GKI too, so the UDP 6666 stream is
  absent.
- **adbd is gone from debug initramfs images tree-wide.** Since
  meta-webos-ports 24b1aadcb (android-tools 35.0.2, 31 Oct 2026), adbd is
  split into `android-tools-adbd`, and `initramfs-android-image.bb` still
  installs only `android-tools`. adbd 35 also requires key approval from
  LuneOS's devmode service, which the initramfs lacks. meta-smartphone
  8771b3ac6 (16 Nov) puts a working adbd back (`android-tools-adbd-initramfs`,
  `ANDROID_INITRAMFS_DEBUG_ADBD`); lagos keeps it at "0" for size.
- **Size.** With `INITRAMFS_DEBUG_SHELL=1` and android-tools, init_boot is
  10,350,592 B against an 8 MiB partition. Without android-tools it is
  4,722,688 B.
- **Build.** The kit's init_boot is built with `INITRAMFS_DEBUG_SHELL = "1"`.
  The commit is meta-smartphone `herrie/lagos` 1204816d.

## Open issues

- Not checked on hardware: the cutout, SMS, GPS fix, sensors, system suspend,
  vibrator, face unlock. No log yet shows camera or call audio working.
- Load average about 15: MediaTek watchdog/IPI kernel threads in D state, no CPU use.
- `org.webosports.service.ipkg` (Preware) SIGSEGV at 364 s in the 15 Nov log; no core.
- Journal gaps, blamed on the stock bootloader's `initcall_debug=1`.
- FuriLabs/biomd#2 (the AIDL fixes) is open upstream.
- Whether lk drops the first 20 cmdline characters (`oem dump_pstore_log` shows
  the "Kernel command line" that arrived).

## Sources

- Stock firmware `lagos_g_user_15_VVOB35.78-188_d845b5_release-keys_CFC.1.zip` (local)
- https://android.googlesource.com/kernel/common (commit `350f378eb496`)
