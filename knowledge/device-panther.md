# Device: panther (Google Pixel 7, Google Tensor G2 gs201)

Google Pixel 7 (`panther`), Tensor G2 gs201, GKI Tier A on bluejay's kernel binary; images built and KMI-verified host-side, never flashed; the bitbake fastboot package is set up but not yet built.

The sibling of the bluejay port (device-bluejay.md): same KMI, literally the same kernel, but an A13-launch device, so it exercises the `init_boot` split that bluejay cannot. It is also the device with the one real HAL regression against bluejay: the composer is AIDL only.

## Status (as of 3 Dec 2026)

| Area | State | Notes |
|---|---|---|
| Boot images | built, header-verified (host-side, 30 Sep) | no panther hardware has run them |
| Vendor modules | 204/204 load-compatible (host-side) | `kmi-crc-check.py` against `vendor_kernel_boot` |
| Fastboot package | configured (meta-smartphone de560e707, 1 Dec), not yet built | § Install |
| Initramfs debug shell | telnet only, no adbd | init_boot has no room for adbd (§ Boot image) |
| Hardware | **a remote tester's Pixel 7 on Android 17 cp2a** | the `init_boot` of the 20261201 testing build boots (user's report, 3 Dec; how far is not recorded); the cp2a debug kit of 2 Dec looped (§ Debug kits on cp2a) |
| Everything else | untested | |

What bluejay's bring-up fixed reaches panther through the shared kernel and initramfs,
with nothing panther-specific to carry: `MODULE_SIG_PROTECT` off and the poison list in
linux-halium-gki 6.1's `luneos_defconfig`, the userdata-resize fix, and the recovery
decision (boot-images.md § Recovery on a GKI device; panther is class 3).

## Platform facts

Read from factory image `panther-bp4a.251205.006` (Android 16 QPR2, sha256 `4455f800…07d3e`).

| Fact | Value |
|---|---|
| SoC / GPU | Google Tensor G2 gs201 / Mali-G710 (big-Valhall) |
| Launch layout | A13-launch: generic ramdisk in `init_boot` (8 MB partition), early modules + dtb in `vendor_kernel_boot` (64 MB partition) |
| Stock kernel | sha256 `2be4a595a21371800d989059ae2bb2085ca8df45d44fa86f0d9ab79629ca2ceb` = bluejay's: `6.1.145-android14-11-gc1de4747ac59-ab14219743`, clang 17.0.2 |
| AVB | vbmeta + chained `BOARD_AVB_INIT_BOOT_*`, rollback index location 4 |
| Factory flash list | `fastboot-info.txt` lists `flash init_boot` and `flash vendor_kernel_boot`; `android-info.txt` requires `partition-exists=vendor_kernel_boot` |

## Kernel

Panther's stock kernel is byte-identical to bluejay's (kernel-build.md § One kernel per
KMI), so the LuneOS Tier A kernel is bluejay's: ACK `android14-6.1-2026-06_r7` (6.1.172) +
`luneos_defconfig`, built by `linux-halium-gki_6.1.bb` with Google's clang 17 r487747c.
`panther.conf` sets `GKI_BOOTIMG = "1"` and `PREFERRED_VERSION_linux-halium-gki = "6.1%"`.
No rebuild and no second sync were needed. The manifest branch
`android-gs-pantah-6.1-android16` has the same project set and is only needed for option B.

KMI check against the device's own modules:

```
python3 kmi-crc-check.py <kernel build dir>/Module.symvers vkb-modules
→ 204 modules checked, 0 would fail to load
```

That includes `vh_mm.ko`/`vh_sched.ko` (the bumped ACK tag covers panther too). The poison
list (`FANOTIFY`, `NET_L3_MASTER_DEV` off) transfers unchanged. `modules.load` is
non-topological here as well: 332 hard-dependency pairs backwards across 107 of 204 modules,
plus 15 softdep edges (`clk_exynos_gs.ko` at line 16, its exporter `cmupmucal.ko` at line 45)
(kernel-modules.md §
`modules.load` is a list, not a dependency order).

## Boot image

Layout class: boot-images.md § Class 3 — A13-launch GKI.

| Stock image | Content |
|---|---|
| `boot.img` | hdr v4, kernel 16,565,921 B, ramdisk size 0, empty cmdline |
| `init_boot.img` | hdr v4, kernel 0, ramdisk 2,657,135 B, os 16.0.0 / 2025-12 |
| `vendor_boot.img` | v4, one PLATFORM ramdisk (24.5 MB), dtb size 0, long gs201 cmdline (`earlycon=exynos4210,0x10A00000 console=ttySAC0,115200 … fips140.load_sequential=1 exynos_drm.load_sequential=1`), bootconfig `load_modules_parallel=true`, `boot_devices=14700000.ufs` |
| `vendor_kernel_boot.img` | v4, ramdisk 6,210,314 B (204 modules in `lib/modules`) + dtb 886,583 B |

| vs bluejay | bluejay (A12 launch) | panther (A13 launch) |
|---|---|---|
| generic ramdisk | inside `boot` | `init_boot` (own partition, 8 MB) |
| early modules | `vendor_boot` DLKM fragment | `vendor_kernel_boot` (own partition) |
| `boot` | kernel + our ramdisk | kernel only |

Built images:

| File | Bytes | Partition | Headroom |
|---|---|---|---|
| `boot-panther-luneos.img` | 16,912,384 | `boot` (64 MB) | 47.9 MB |
| `init_boot-panther-luneos.img` | 6,639,616–6,647,808 | `init_boot` (8 MB) | ~1.66 MB |
| `boot-panther-luneos-debug.img` | 23,547,904 | `fastboot boot` only | — |

Those sizes are the 30 Sep hand build. On 16 Nov the release initramfs measured
4,115,806 B compressed; a debug-shell build with adbd would be 9,344,775 B on aarch64 (as
measured on brax3), over the 8 MiB init_boot, so `ANDROID_INITRAMFS_DEBUG_ADBD` defaults to
`"0"` here and the debug-shell initramfs measured 4,118,775 B (boot-images.md § Debug
images). The two-image layout, the 8 MB init_boot budget and the self-contained debug image:
boot-images.md § Class 3 (panther is its example). The initramfs is device-agnostic (bluejay's) and
carries the userdata-resize fix, whose bug was found on panther's kit (boot-images.md § The
userdata-resize-on-UFS bug).

## Vendor and GSI

Same bp4a vendor build as bluejay (HAL surface: hal-userspace.md § HIDL vs AIDL), with one
regression: the composer is **AIDL composer3 V4 only** (`hwc3-default.xml`), so panther cannot
use the sargo/bluejay HIDL display path and depends on libhybris' composer3 support, which no
shipping port exercises yet. **The biggest single risk on panther.**

No VNDK → Halium 16 GSI (`halium_arm64`); gbinder ApiLevel from the vendor at boot.

## Yocto

Layer `meta-google`, `MACHINE=panther` (yocto.md § GKI device machines):

```
MACHINE=panther bitbake luneos-bootimg-gki            # boot, init_boot, debug image
MACHINE=panther bitbake luneos-dev-fastboot-package   # the flashable zip
```

`ANDROID_BOOTIMG_INIT_BOOT = "1"` in `panther.conf` is what splits kernel and ramdisk.

## Install

Pure fastboot (installing.md § Flash steps per layout class). Since 1 Dec 2026
(meta-smartphone de560e707) panther builds `luneos-dev-fastboot-package` like bluejay,
sargo and tangorpro (installing.md § Flash kits, "The bitbake-built kit"). Its
`flash.sh` flashes the generated flags-3 `vbmeta-disabled.img` (verity/verification
off) → `boot` → `init_boot`, both on the current slot only (`FASTBOOT_BOOT_PARTITIONS =
"boot"`, as on bluejay, so the other slot stays consistent for anti-rollback) →
`userdata.img` (a `luneos-dev-image` built for `MACHINE=panther` plus the pinned GSI as
`android-rootfs.img`) → reboot. `init_boot` comes in through `FASTBOOT_INIT_BOOT_IMAGE`,
which `meta-android-halium.inc` sets for `ANDROID_BOOTIMG_INIT_BOOT = "1"`. As on bluejay,
the Pixel bootloader has not been tried with the generated vbmeta header rather than the
stock bp4a vbmeta flashed with `--disable-verity --disable-verification`.

The earlier hand-made kit (30 Sep) did the same in `install.sh`, with a 3,774,873,600 B
`userdata-luneos.img` holding bluejay's rootfs and GSI files; `make-userdata.sh` rebuilt it.

**Android 17 (cp2a):** redone on 2 Dec 2026 against factory image
`panther-cp2a.260705.006` (zip sha256 `ed94a24e…72b0b`). Stock kernel
`6.1.157-android14-11-gbd23337e42e7-ab14791245`: same android14-6.1 KMI, and the LuneOS
kernel's `Module.symvers` loads every stock module: `vendor_kernel_boot` 204/204,
`vendor_dlkm` 328/328, `system_dlkm` 59/59, no FAIL (`kmi-crc-check.py`). So the same
LuneOS boot images serve bp4a and cp2a. What differs is `vbmeta`: cp2a's rollback index
is 1783209600 (2026-07-05) against the kit's bp4a vbmeta at 1764892800 (2025-12-05).
On a cp2a phone flash cp2a's own `vbmeta.img` with `--disable-verity
--disable-verification`, never bp4a's, and never any other bp4a partition
(installing.md § Anti-rollback). Google's May 2025/May 2026 bootloader ARB bumps list
Pixel 6/8 and Pixel 10, not Pixel 7.

## Debug kits on cp2a (Dec 2026)

`panther_20261202_cp2a` (cp2a's own vbmeta, debug boot and init_boot images) looped, while
the 20261201 testing-build `init_boot` booted on the same phone. Not compression: every
panther image is one gzip stream and the kernel was the same build; the bluejay Android 12
LZ4 problem (debugging.md § 1.10) does not reach panther's A13+ bootloader.

The cause was the debug path itself. The debug `init_boot` has the debug shell built in and
both boot images carry `enable_adb`, so init calls `panic "Initramfs Debug Mode"`, and
`panic()` first walked `modules.load` raw: `ufs-pixel-fips140.ko` (line 98) loaded without
its `fips_*_lba` options before `dwc3-exynos-usb.ko` (line 100), and the FMP self-test
panicked. The release init_boot ignores `enable_adb`. Fixed in meta-smartphone 98361c76f
and 186d38289 (boot-images.md § Init patch history); the round-2 kit is
`panther_20261203_cp2a`, result not yet in.

- **Never set `initrd_log_fail` on panther**: its failure dump targets `init_boot_a`, the live
  init_boot partition.
- What bluejay's A16 port fixed in shared code reaches panther too: pkvm-modprobe (b5e5524be)
  and the host network namespace for `rild_exynos`/`cbd` (888fa02b4), if panther's vendor
  has them (not checked). The bluejay `mali_kbase` patch is tied to bluejay's sha256s and does
  not touch panther's Mali-G710 driver; whether that driver has the same container-PID bug
  is not checked (graphics.md § Mali in a pid namespace).

## Open issues

- `luneos-dev-fastboot-package` not built yet for panther (needs a `MACHINE=panther`
  `luneos-dev-image` rootfs); its contents are checked only through `bitbake -e`.
- Nothing flashed or booted yet. First checks on a boot: `journalctl -b | grep -i "gbinder
  ApiLevel"`, `dmesg | grep -iE "disagrees about version|Unknown symbol"` (expect nothing),
  `lsmod | wc -l` (expect ~204).
- AIDL composer3 under libhybris: unexercised by any port.
- Mali-G710 under libhybris: unproven; carry the same Mali patch set as bluejay.

## Sources

- https://android.googlesource.com/kernel/manifest (branch `android-gs-pantah-6.1-android16`)
- https://developers.google.com/android/images (factory image `panther-bp4a.251205.006`)
