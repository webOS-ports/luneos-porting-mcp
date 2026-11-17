# Device: titan (Unihertz Titan, MediaTek MT6771)

Unihertz Titan (`titan`), MediaTek MT6771 (Helio P60), Tier B on its Android 10
vendor, kernel built from UBports' halium-10.0 tree. First LuneOS UI on 12 Nov 2026;
the owner calls it working (17 Nov 2026).

The Titan Pocket's older, square sibling (device-titanpocket.md). It shares the SoC,
the boot image geometry and the `unihertz-mt6771.inc` include, but not the kernel
tree, the board dtb, the vendor or most peripherals, so the two cannot share a build.

## Status (as of 17 Nov 2026)

*owner* = confirmed by the owner on the phone; *measured* = read on the phone over adb.

| Area | State | Notes |
|---|---|---|
| Kernel, boot, container | works (owner, 12 Nov) | black screen until libladder.so's `FormatFrame` import was made weak (meta-webos-ports c7bf2311a) |
| Display / UI | works (owner) | the compositor drives 1440×1440; `titan.conf` says 1430x1440 and is marked VERIFY |
| Screenshot (Volume Down + Power) | **hard crash in the shipped kernel** | fixed by kernel b80752be04ca ("mali: don't cache-sync imported memory the kernel does not map"), tested by hand; only on the local branch `herrie/titan-mali-fb-sync`, not in the recipe's SRCREV |
| Backlight, LEDs, keyboard backlight | work (owner, 12 Nov) | the charge light is kept after a notification (f84fcb310) |
| Keyboard | works (owner) | double letters fixed (9df317694, ae0a6877f); counts as a hardware keyboard |
| Keyboard scroll (kbdscroll) | works (owner, 12 Nov) | |
| Red side key | works (owner, 13 Nov) | Settings > Buttons (meta-webos-ports 8e47a3fcc) |
| Touch | works (owner) | Synaptics DSX, plus an `mtk-pad` touch surface under the keys (protocol A); the controller now suspends before the panel (9ab2f3bc0) |
| Wi-Fi | works (owner, 12 Nov) | wake-on-WLAN fix 13 Nov |
| Bluetooth | scans (owner, 12 Nov) | needed the bluebinder LE workaround `26:18,27:24` (meta-webos-ports fd325ca82); audio over BT not checked |
| Modem | SIMs register (owner, 12 Nov) | RIL busy loop fixed with ViLTE/ViWiFi off (52e8965a0, 9fce1974f); calls, SMS, data not checked |
| Audio | works (owner, 12 Nov) | pulseaudio loads `libcgrouprc.so` from the stock Android 10 system partition (cb075f2ee), so that partition must stay stock; headset detection works; call audio not checked |
| Camera | works (owner, 12 Nov) | |
| Fingerprint | works (owner, 15 Nov) | Chipsailing on TrustKernel; SPI clock in kernel f84fcb310; the titan image fix is 63369079a |
| NFC | reads tags (owner, 12 Nov) | ST21NFC; polling limited to NFC-A/B (8f5699112) and paused while the display is off |
| Vibrator, FM radio | work (owner, 12 Nov) | |
| Charging, battery | charges (measured, 16 Nov) | from a PC or hub port the input limit settles at 100 mA, below the phone's draw; no wall-charger result |
| Suspend | works (measured, 16 Nov) | 29 h on battery, 85 to 63 %, awake 1.3 %; the health HAL's 10-minute wake alarm removed (9fb425f9d) |
| GPS | untested | |

## Platform facts

| | |
|---|---|
| SoC | MT6771, arm64 (the include names P60/P70) |
| Storage | eMMC and UFS models; one `titan_defconfig` for both; userdata is `/dev/mmcblk0p36` (eMMC) or `/dev/sdc36` (UFS) |
| Vendor | Android 10, VNDK 29; device name `Titan`, adaptation `adaptations/Titan` (meta-webos-ports f2d3a1c42) |
| GSI | Halium 16.0 `halium_arm64` (generic halium-luneos-16.0 rootfs) |
| Recovery | a real recovery partition; Volume Up enters it, fastboot is in its menu |

Differences from the Pocket: Android 10 vendor instead of 11; Synaptics touch instead
of Goodix; Chipsailing fingerprint instead of Sunwave; health HAL 2.0 instead of 2.1;
the vendor configstore HAL crash-loops under Android 16's seccomp policy and is
disabled (314ff9b0a).

## Kernel

`linux-unihertz-titan_git.bb`, 4.14.141, from `shr-distribution/linux` branch
`unihertz-titan/4.14/halium-10.0` at SRCREV d6ea207b70a7: UBports' halium-10.0
(fc94895e6dcc) plus our GCC 15 warning fixes and device fixes. The Pocket uses a
different tree (4.14.186, halium-11.0).

## Boot image

Header v2, page size 2048, gzipped `Image.gz`; kernel at 0x40080000, ramdisk
0x55000000, tags/dtb 0x54000000, as on the Pocket. The dtb is the stock dt_table
`unihertz-titan.dtb` (112,135 B, one entry). `os_version` 0x14000198 (10.0.0,
2025-08).

**AVB:** the Titan has no vbmeta partition; lk reads the top-level vbmeta from boot's
footer. The footer needs flags 2 (meta-smartphone 049d34734): with flags 0, Volume Up
to recovery or fastboot hung lk ("watchdog timeout in LK").

## Install

No A/B. From recovery's fastboot: write `boot`, then a userdata image that holds
`rootfs.img` and `android-rootfs.img`; vbmeta stays stock. The kit is
`~/webos/LuneOS/staging/titan-staging` (`install.sh`, `flash-boot.sh`,
`make-userdata.sh`). The first install wrote userdata from BROM with mtkclient,
because fastboot was out of reach then.

## Yocto

| File | Role |
|---|---|
| `meta-unihertz/conf/machine/titan.conf` | includes `conf/machine/include/unihertz-mt6771.inc` |
| `meta-unihertz/recipes-kernel/linux/linux-unihertz-titan_git.bb` | the kernel |

## Open issues

- Screenshot crash: move kernel b80752be04ca into the recipe's branch and SRCREV;
  a rebuilt image brings the crash back until then.
- `titan.conf`: the panel size (1430x1440 vs the 1440×1440 the compositor drives);
  the FM comment "not yet tried" and the layer README's "Nothing has run on
  hardware" are out of date.
- Charging from a PC or hub port: the input limit settles at 100 mA.
- The wakeup reason file stays empty (needs a kernel patch).
- Calls, SMS, data, GPS, Bluetooth audio, call audio: not checked.
