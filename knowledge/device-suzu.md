# Device: suzu (Sony Xperia X, Qualcomm MSM8956)

Sony Xperia X (`suzu`, F5121/F5122), MSM8956, Tier B on a 4.9 kernel and an unofficial LineageOS 20 vendor kept on the `oem` partition: fully working per the owner (28 Dec 2026), cellular untested.

A 2016 phone that launched on Android 6 with no vendor partition. Chippa-a's unofficial LineageOS 20 makes it Treble by putting the vendor on `oem`, and LuneOS runs the shared GSI over that vendor image with the generic `halium-arm64` rootfs. Worth reading for four generic traps it found: the vendor on `oem`, `/odm` as a directory inside the vendor, UBWC buffers the display rejects, and a touchscreen udev does not recognise.

## Status (as of 28 Dec 2026)

The owner reports everything working and tested except cellular. The Notes column gives what
the commits record of each fix; lines with nothing there rest on the report alone.

| Area | State | Notes |
|---|---|---|
| Boot, display, UI | works | needed the `HW_RENDER` usage fix in libhybris (§ Subsystem notes) |
| Touch | works | pinned by name, `clearpad` |
| Wi-Fi, networking | works | `ANDROID_PARANOID_NETWORK` off in the kernel |
| Bluetooth | works | needs an address property the GSI does not carry |
| Cameras | work, back and front | `/odm` bind, a VFE40 kernel patch and a VFE clock property |
| Audio, sensors, GNSS, NFC, fingerprint | work per the owner | |
| Cellular (calls, data, SMS) | **untested** | |

## Platform facts

| Fact | Value |
|---|---|
| SoC / GPU | Qualcomm MSM8956 (Snapdragon 650) / Adreno 510; Sony "loire" platform |
| Models | F5121 single-SIM (32 GB), F5122 dual-SIM (64 GB): the userdata partition differs per model |
| Layout | not A/B, no `super`, no vbmeta partition; recovery lives in `FOTAKernel`, so flashing `boot` leaves it alone |
| Vendor partition | none: `fstab.qcom` has `/dev/block/by-name/oem /vendor`, and the devicetree fstab node is deleted |
| Display | 5.0" 1080x1920, 441 ppi (the DSI panel reports none; Android's density bucket is 420) |
| Cameras | imx300 back, imx214 front |
| Console | `ttyHSL0`, unverified: no debug UART on a retail phone |

## Kernel

`linux-sony-suzu`: Chippa-a's CAF msm-4.9 tree (4.9.337, lineage-20), the kernel the vendor
was built with. The official LineageOS trees for loire stop at 18.1 and kernel 3.10.

- Config: `loire_defconfig` + `suzu.config`, as LineageOS selects them, then `luneos.cfg`
  (systemd, LXC namespaces and cgroups, BlueZ over vhci, Waydroid, netconsole) and vince's USB
  function fixups (device-vince.md).
- **`ANDROID_PARANOID_NETWORK` off.** With its Kconfig default only root and group inet
  (3003) may open IPv4/IPv6 sockets, and LuneOS services run as users outside that group: no
  network. Off here as on the other legacy kernels.
- Built with GCC 15 (kernel-build.md § Old BSP vs modern toolchain). Patches 0001-0006 are
  vince's for the same kind of tree. 0007, 0008, 0010 and 0011 fix what GCC 15 reports, four
  of them real bugs: a partly cleared audio effects command, a quarter-cleared IPA scratch
  buffer, a camera regulator loop that always stopped after the first entry, and a probe
  that compared instead of assigned. 0009 keeps techpack/audio's `-Werror` except for a
  maybe-uninitialized false positive. 0012 gives seven functions a `(void)` prototype, so
  clang 15 and later build it too (also built out of tree with clang 14.0.6 and clang 21).
- 0013: Sony's Open Devices sizing of the VFE40 write-master UB on 8x56/8x76, 1656 instead
  of the generic 1144 (§ Subsystem notes, cameras).
- `KERNEL_DEBUG_BOOT_TO_ADB` puts `enable_adb` in `CONFIG_CMDLINE` for a debug kernel.

## Boot image

Header v0, `Image.gz-dtb` (the loire dtbs appended, no dtbo), 4096-byte pages and the
addresses of loire-common's mkbootimg arguments, asserted in a `do_deploy` postfunc
(boot-images.md § Header v0 with an appended device tree).

## Vendor and GSI

Only the `vendor.img` of the LineageOS 20 build is used (VNDK 33), built in the Halium 13.0
(lineage-20.0) tree from Chippa-a's device and blob trees; LuneOS never runs LineageOS
itself. The shared GSI sits next to the rootfs on userdata as `android-rootfs.img`.

- **The vendor is on `oem`.** Neither of `mount-android.sh`'s lookups found it;
  it now falls back to the `oem` partition when no vendor partition exists (meta-smartphone
  b239bfda7). Applies to any phone made Treble by its ROM.
- **`/odm` is a directory in the vendor.** A device without an odm image gets the build
  system's default `TARGET_COPY_OUT_ODM`, `vendor/odm`, and stock Android's `/odm` is a
  symlink there; the GSI's is a plain directory, so the container had no `/odm/lib`. The
  camera stack dlopens its sensor libraries from there: 0 cameras. When no odm partition is
  mounted and the vendor carries a non-empty `odm/`, `mount-android.sh` binds it to the
  host `/odm` (791d70a02).

## Subsystem notes

- **Display: black screen with every frame rejected.** The window's buffers had only
  `HW_COMPOSER | HW_FB` usage. QTI gralloc1 then enables UBWC for them without asking the
  GPU, so `vendor.gralloc.disable_ubwc` is ignored; the buffers came out flagged UBWC at the
  linear size and mdss refused them: `Buffer size=8355840, expected size=8417280`. libhybris
  now asks for `HW_RENDER` as well, as Android's FramebufferSurface does (a70e3d882).
- **Touch.** Sony's `clearpad` driver reports the multitouch axes but no `BTN_TOUCH` and no
  `INPUT_PROP_DIRECT`, so udev tags it only `ID_INPUT_KEY`, never `ID_INPUT_TOUCHSCREEN`,
  which both the derivation and evdevtouch's own discovery rely on.
  `deviceinfo_touchscreen_by_name="clearpad"` hands the compositor the node directly, and
  the touchscreen is kept out of the key devices.
- **Bluetooth.** The vendor's HAL aborts with `Open: No Bluetooth Address!` unless an
  address property is set. LineageOS sets `ro.bt.bdaddr_path` in loire-common's
  `system.prop`, which the GSI does not carry; `bt-bdaddr-suzu.rc` sets it through
  `65-extra-init`.
- **Front camera, two faults behind each other.** First `VFE1 pix0 overflow` at stream
  start: the front camera runs on a single VFE and the generic UB size was too small (kernel
  patch 0013). Then `camif violation` and a VFE IOMMU page fault, on stock LineageOS 20
  too: the vendor's `libmmcamera2_iface_modules.so` derives the VFE clock from the line
  length, 138.7 MHz, while the imx214 in its 2x2 binned mode bursts each line at about 319
  Mpixel/s. `persist.camera.isp.clock.optmz=0` clocks the VFE at the sensor's
  `op_pix_clk` (319.2 MHz) instead (`camera-vfe-clock-suzu.rc`). The back camera was
  unaffected throughout.
- **Per-machine `PR` suffixes of android-system** have to sort above what is already built:
  meta-luneos appends `.3` after meta-sony's, so `.1` gave `r20.1.3`, below the `r20.3`
  built before the suzu append existed (`version-going-backwards`); `.4` gives `r20.4.3`.

## Yocto

Layer `meta-smartphone/meta-sony`, `MACHINE=suzu`: the machine builds the kernel and boot
image, and the rootfs is `halium-arm64`'s, so nothing in `MACHINE_EXTRA_RDEPENDS` reaches
the phone; what suzu needs at runtime comes from `luneos-device-config`'s
`adaptations/suzu/deviceinfo` (the directory name is the vendor's
`ro.product.vendor.device`) and meta-sony's `android-system` files.

## Install

Fastboot (installing.md § Flash steps per layout class). The vendor image is written once,
`fastboot flash oem vendor.img`, and is not in the kit. `luneos-dev-fastboot-package` then
flashes `boot` (one partition) and a userdata image holding `rootfs.img` and the GSI,
grown to the partition on first boot. No vbmeta step (`FASTBOOT_VBMETA_PARTITION = ""`).

## Open issues

- Cellular is untested.
- `suzu.conf` and the adaptation's deviceinfo still carry "not tried under LuneOS" and "not
  yet checked on a booted device" comments from before the first boot.

## Sources

- meta-smartphone `meta-sony`: 8e21c2564, 1c3c3e1a7 (30 Nov 2026), 966e4ee11 (15 Dec 2026)
- Chippa-a's unofficial LineageOS 20 for loire (kernel, device and blob trees)
