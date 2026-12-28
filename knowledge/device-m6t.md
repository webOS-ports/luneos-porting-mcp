# Device: m6t (Meizu M6T, MediaTek MT6750)

Meizu M6T (`m6t-halium`), MT6750, Tier B: an Android 7 vendor with no Treble under the 32-bit shared GSI on a 3.18 arm64 kernel; UI, Wi-Fi, BT, audio, sensors, cameras and Waydroid work.

The oldest MediaTek vendor in the tree and the port that pushed the legacy-vendor tooling furthest: a 64-bit Flyme build with no `/vendor` partition, served by a 32-bit GSI, with the HAL services it never had built from a Halium 9 tree and the gaps closed by shim libraries. The general mechanisms are in gsi-building.md § An Android 7 MediaTek vendor and § A root path the GSI has no directory for; this file is how they combine on one phone.

## Status (as of 28 Dec 2026)

Each line is what the commit that fixed it records as checked on the phone.

| Area | State | Notes |
|---|---|---|
| Boot, UI | works (24 Dec) | launcher up after a reboot, no failed units |
| Wi-Fi, Bluetooth | work (24 Dec) | connman must be kept off the modem interfaces (§ Subsystem notes) |
| Audio | playback works (24 Dec) | `sink.primary` / `source.droid` |
| Sensors | values through sensorfw (24 Dec) | 32-bit sensors service with the mt6750 HAL |
| Cameras | both give a preview and full-size pictures (25 Dec) | Android 7 camera HAL behind the Android 9 provider |
| Modem | both slots, SIM read, networks found on LTE, UMTS and GSM (24 Dec) | **not registered**: the SIM at hand was accepted by none of them |
| GNSS | receiver starts and reports every second | no fix yet (indoors) |
| Keymaster | in the secure world, `isSecure=1` (26 Dec) | no attestation (`supportsAttestation=0`) |
| Fingerprint | set up (25 Dec) | 64-bit secure-world programs run outside the container; a result on the phone is not recorded in the commit |
| Waydroid | runs Android 17 (25 Dec) | started with the first Android app; 1 GB zram (§ Waydroid) |
| Calls, data, SMS | untested | no accepted SIM |

## Platform facts

| Fact | Value |
|---|---|
| SoC / board | MediaTek MT6750, board `wt6750_66_b_n`; `ro.board.platform` is `mt6755`, the HAL modules are `*.mt6750.so` |
| Codename | `M6T`: what `luneos-adaptation --codename` and `ro.product.device` return, so the adaptation directory and the stub list carry that name |
| Display | 720x1440, 282 ppi |
| Memory | 2 GB; the Waydroid commits count 1.75 GB |
| Cameras | IMX278 back, S5K4H7 front |
| Sensors | MMC3630X magnetometer; one `m_alsps_misc` device for light and proximity |
| Fingerprint | Goodix, in the home button, reachable only from the secure world (Microtrust TEE) |
| Partitions | no `/vendor`; no fastboot and no custom recovery |

## Kernel

`linux-meizu-m6t-halium` 3.18.140, the ReMeizu MT6750 3.18 tree with the M6T boot fixes,
defconfig `meizu_m6t_noMMC_defconfig`, `KERNEL_IMAGETYPE = "Image.gz-dtb"` (appended DTB),
`CONFIG_MODULES` off. The source is arm64 only while the userland is 32-bit
(`CONFIG_COMPAT`), so there are **two machines**: `m6t-halium-kernel` (aarch64) builds the
kernel, initramfs and `boot.img`; `m6t-halium` (armv7, cortexa8 tune, `linux-dummy`) builds
the rootfs, GSI and vendor.

Four fixes made it boot when built with GCC 15:

- two source edits: the `ram_console_init` field order, and skipping `mt_dcm_init`;
- `-fno-store-merging`: GCC 15 merged adjacent stores into an unaligned 64-bit write to the
  Device-mapped ram_console buffer;
- `-mstrict-align`: no unaligned access to Device memory at all.

`KCFLAGS` also carry `-mno-outline-atomics -fno-tree-loop-distribute-patterns`, and
`LIBGCC` is overridden on the make line with the staged target `libgcc.a`, since the
reproducible-build prefix maps rewrite the path the Makefile asks the compiler for. General
3.x gaps: kernel-build.md § Legacy 3.x kernels.

## Boot image

Header v0, page size 2048, bases read from the stock `boot.bin`: kernel `0x40080000`,
ramdisk `0x45000000`, second `0x40f00000`, tags `0x44000000`. Command line
`bootopt=64S3,32N2,64N2 androidboot.selinux=permissive no_charger_mode initrd_log_fail
initrd_log_part=cache`.

- **`charger_mode="boot"`** in the initramfs' `machine.conf`: with a USB cable attached
  `luneos-charger --detect` reports a charger boot whatever `no_charger_mode` says, the
  charger UI exits, the initrd powers off and the bootloader re-enters charger mode, an
  endless ~38 s reboot loop on any cabled boot.
- **A baked-in `/adb_keys.seed`** is authorised on boot, so a phone with no working screen
  is reachable over adb (no-op without the file).
- **ext4 features.** The 3.18 ext4 driver refuses `metadata_csum_seed` (Linux 4.4) and
  `orphan_file` (5.15), both e2fsprogs defaults now: the rootfs and the userdata wrapper
  were unmountable and `mountroot` hung at a backlit black screen. Both are built with
  `^64bit,^metadata_csum,^metadata_csum_seed,^orphan_file` (`EXTRA_IMAGECMD:ext4`,
  `USERDATA_IMAGE_FEATURES`).

## Vendor and GSI

The 32-bit shared GSI (`halium_arm`) with a `vendor.img` derived from a monolithic Halium 9
build (LineageOS 16.0, VNDK 28) that carries the phone's Android 7 MediaTek libraries. The
derived image is published (`m6t-halium-vendor.img`, sha256 `9f14412a…128c514d`, with
`M6T-halium-device.tar.gz` in the `halium-luneos-20261220` release) and fetched by sha, so
the GSI stays the pristine shared one. An earlier arm64-GSI attempt failed: a 64-bit
compositor cannot use the 32-bit hwcomposer and gralloc, and loading the HAL in process hit a
libgui ABI clash.

- **Composer and allocator as services.** The old build let SurfaceFlinger load
  `hwcomposer.mt6750.so` in process and never ran a composer service; surface-manager wants
  a served `IComposer` (`failed to get hwcomposer service`). The Android 9
  `composer@2.1-service` and a 32-bit allocator service are added
  (`HALIUM_LEGACY_BINDERIZED_HALS`), with `deviceinfo_force_hwc2="1"`.
- **VINTF manifest.** The vendor kept its HIDL manifest at the pre-Treble flat
  `/vendor/manifest.xml`, which current VINTF ignores: hwservicemanager refused both
  services (`must be in VINTF manifest in order to register/get`). The recipe ships a
  `/vendor/etc/vintf/manifest.xml`.
- **HAL names.** `ro.hardware.*` properties are seeded so `hw_get_module()` finds the
  `mt6750` modules on an `mt6755` platform, `ro.hardware.audio.primary=mt6750` and
  `ro.hardware.keystore` included (without the last the keymaster falls back to software).
- **64-bit leftovers.** The vendor's allocator, configstore and vndservicemanager are 64-bit
  and cannot start; 32-bit ones replace them. 64-bit ICU and liblogwrap in `/vendor/lib`
  hid the 32-bit ones, its `libxml2.so` wants an ICU 56 that exists in no 32-bit form, and
  the 64-bit configstore seccomp policy killed the 32-bit service with SIGSYS: all dropped.
- **Shims** (`m6t-vendor-shims`): `libmali_compat.so` for `libGLES_mali.so` and
  `gralloc.mt6750.so`, `libpermcache_shim.so`, `libmtk_hwc_shim.so`, RIL, GPS and camera
  shims, and a `libimsg_log.so` for Microtrust's keystore library. Daemons that call
  `liblog` without linking it (`fuelgauged`, `nvram_daemon`, `thermal_manager`, `mnld`,
  `gsm0710muxd`) get it added.
- **Services left out.** Each was restarted by init every five seconds for ever, which kept
  the idle load above 10: 64-bit programs (`aal`, `thermald`, `teei_daemon`,
  `vendor.wifi_hal_legacy` and others), calibration daemons for magnetometers the phone does
  not have, `pq`, and programs that need the Flyme framework. `stop_modem` must be listed
  too: it waits for a property, and `start-android-hals.sh` starts those.
  `mediaextractor` is stubbed.
- **`/protect_f` and `/protect_s`** for `ccci_fsd` come from the container-root overlay
  (`ANDROID_ROOT_OVERLAY = "1"`).

## Subsystem notes

- **Modem.** Both modem processors are started: the first does not finish switching the
  radio on before the second, for CDMA, has booted. `mtk-ril.so` runs in the 32-bit rild of
  `HALIUM_LEGACY_A9_MTK_RIL`, with the two calls it wants from MediaTek's libnetutils in a
  shim (`HALIUM_LEGACY_RENAME_LIBS = "librilmtk.so:librilimp.so"`).
- **connman took the modem interfaces for Wi-Fi cards.** The 3.18 `ccmni` driver answers
  every ioctl it does not know with success, `SIOCGIWNAME` included, so `ccmni0..17` and
  `cc3mni0..7` looked like wireless devices and enabling Wi-Fi never reached `wlan0`. Both
  prefixes are blacklisted for this machine.
- **Audio.** Only the legacy `audio_policy.conf`, so `WEBOS_PCM_OUTPUT_MASTER =
  "sink.primary"` and `WEBOS_PCM_INPUT_MASTER = "source.droid"`; with the defaults every
  stream stayed on a virtual sink. The stock firmware's `audio_device.xml` replaces the
  empty one of the Halium 9 build, without which the HAL cannot switch the speaker or a
  microphone on.
- **Sensors.** The HAL lists two proximity sensors and reports both when one is enabled, the
  second with a distance of -1: every "far" was followed by a "near". sensorfw ignores
  events from a sensor that is not in use. The light sensor is found under
  `m_alsps_misc`. While sensorfwd could not open its hardware every display wake waited
  about 6 s; the Qt sensors plugin asks without blocking now.
- **Cameras.** The Android 7 HAL runs behind the Android 9 camera provider as a HAL3 device.
  `libm6t_camera_shim.so` supplies what the HAL's libraries expect of Flyme and Android 7
  and gives the IMX278 the metadata of the OV13855, as the vendor has none for it. A
  `media_profiles.xml` is shipped; cameraserver needs one per camera. The front camera's
  mounting angle is patched from 90 to 270, or the picture is upside down. GStreamer
  remembers a plugin that failed to load: gst-droid failed once before the Android side was
  complete and the camera source stayed unknown, so the gate removes such a registry.
- **Keymaster.** Keymaster 3.0 as a service, so its VNDK library loads in a vendor process.
  The keymaster1 TEE has no begin-time auth-token concept and AOSP's passthrough leaves
  enforcement to the old keystore daemon, so a key requiring user authentication was usable
  with no token. The rebuilt passthrough checks that a token is present, names the key's
  secure user id and carries the operation's challenge. It does **not** verify the token's
  MAC: defence in depth, not a secure-world guarantee.
- **Fingerprint.** `m6t-fingerprint` runs the 64-bit secure-world programs outside the
  32-bit container, in a small 64-bit Android runtime made from the phone's firmware by
  `build-runtime.py`; they register their HIDL services with the container for biomd.
- **Display rotation.** The kernel no longer turns the picture by 180 degrees, so the
  rotation settings are gone; `touch_rotate` is 0.

## Waydroid

- Android 17 draws with this vendor's Mali driver, which allocates a `Region` with the 20
  bytes it had in Android 7; without `libmali_compat.so`'s Region of that layout the heap
  of every app that draws was corrupted. `libbwc.so` named a `libnetutils.so` Android 17
  lacks. The thermal HAL is not declared: its service is 64-bit and Waydroid's
  system_server waited for it for ever.
- The 64-bit vendor takes the 32-bit images, so the host's `/vendor/lib64/egl` is not bound;
  no partial updates in hwui, which the Mali driver offers and then refuses.
- **Memory.** Android does not start at boot but with the first Android app. zram went from
  350 MB to 1 GB: with 350 MB full, touches took seconds to a minute. On a 3.x host lmkd
  gets no memory-pressure signal and never ends a cached app, so
  `WAYDROID_MAX_CACHED_APPS` is 12 (42 app processes instead of 60, 733 MB in swap instead
  of 901, five of six apps back without a restart; with 6 all had to start anew).
- **FBE is not viable on 3.18**: no v2 fscrypt keyring ioctl for the SDK-37 vold;
  `vdc cryptfs enablefilecrypto` exits 25 and init reboots.

## Yocto

Layer `meta-smartphone/meta-meizu`.

`MACHINE=m6t-halium-kernel` builds the arm64 kernel, the initramfs and `boot.img`;
`MACHINE=m6t-halium` builds the 32-bit rootfs with the GSI and vendor as a userdata image
(`IMAGE_FSTYPES += "ext4 userdataimg"`).

The image recipe is `android-system-image-m6t-halium-gsi.bb` (legacy-gsi and
legacy-a9-services includes); the adaptation is `luneos-device-config`'s
`adaptations/M6T/deviceinfo`.

## Install

No fastboot and no custom recovery: `boot.img` and the userdata image are written from the
MediaTek preloader with mtkclient (soc-mediatek.md § Install over BROM/preloader). The rootfs
is an ext4 wrapped in a userdata image and grown on first boot.

## Open issues

- **The kernel recipe builds from a local tree** (`externalsrc` on an absolute path); the
  commit that added the layer names `shr-distribution/linux` branch `m6t/3.18/gsi` as its
  home. Nobody else can build the kernel until the recipe fetches from there.
- The fingerprint runtime tarball is local too.
- Not registered on a network; calls, data and SMS untested.
- No GNSS fix seen.
- The keymaster passthrough accepts a token forged for the right user.

## Sources

- meta-smartphone `meta-meizu`, a1a8d1c7f to 6d9204702 (24-28 Dec 2026)
- https://github.com/webOS-ports/halium-images (release `halium-luneos-20261220`)
