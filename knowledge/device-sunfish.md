# Device: sunfish (Google Pixel 4a, SM7150-AB)

Google Pixel 4a (`sunfish`), Qualcomm SM7150-AB / Snapdragon 730G, Tier B pre-GKI on a LineageOS 23.2 vendor; boots to the LuneOS UI, with our own build of its vendor modules.

Runs the generic `halium-arm64` rootfs and the Halium 16 GSI over a LineageOS 23.2
vendor, modelled on sargo (same vendor family, Qualcomm/Adreno libhybris path, A/B +
boot header v2). What makes it its own case is its vendor kernel modules: the
LuneOS config delta moves most exported CRCs, so the port builds the vendor's
modules itself and overlays them (kmi-crc-matching.md § Step −1 — first ask whether
you need to match at all). Also the device behind two general rules: the authority
for a kernel config is the vendor whose modules the device loads, not the OEM
(kmi-crc-matching.md), and read *every* fstab the vendor ships (connectivity.md §
Modem failures on the Android side).

## Status (as of 17 Nov 2026)

**Fully working, confirmed by an end user on 17 Nov 2026** on a current kit
(`sunfish_20261116.zip` was the newest; which kit the user ran is not recorded).
No per-subsystem log of that test is on record, so the table below is still the
last measured one. Builds since then:

- the release kit `sunfish_20261116.zip` and its debug twin (adbd that accepts any
  computer, plus telnetd; meta-webos-ports 9f12e3d39);
- the device's own stub list in its image (meta-smartphone 4cbb25b27);
- WireGuard (meta-smartphone 6b05a59d4, meta-webos-ports d49665f16);
- gbinder's `ApiLevel` taken from the vendor (meta-webos-ports 053578e6a), the NFC
  fix below;
- the fetched android-clang (meta-smartphone 7bc9eabd2).

Last measured results, kit rev 9 (25 Sep 2026), superseded by the end user's report:

| Area | State | Notes |
|---|---|---|
| Boot, container | works (hardware) | |
| Display, GPU/EGL, compositor | works (hardware) | needed the Clang kernel (TrustZone) and the firmware_mnt mount; a display-manager/compositor desync causes random locking |
| Touch | works (hardware) | FTS driver built in |
| Modem / RIL | partly | `SIM card OK`; ofono 2.19 SEGVs right after the SIM file reads (see Open issues) |
| DSPs (cdsp, venus) | works (hardware) | |
| Our vendor-module build | booted | rev 7 staged the modules but its rootfs lacked the overlay; rev 8 ships both halves, rev 9 changed only the kernel |
| Wifi, audio, sensors, BT | unknown | depend on the module overlay; the rev 8 result is not recorded |
| Camera | broken | VINTF registration (the owner reported using the Camera app on an earlier revision) |
| Fingerprint | broken | the HAL never starts |
| NFC | unknown | a stale gbinder `ApiLevel` was the suspected cause; fixed in rev 8's rootfs, not retested |
| Power button | unreliable | same desync as above |

## Platform facts

| Fact | Value |
|---|---|
| SoC | Qualcomm SM7150-AB (Snapdragon 730G), Adreno 618. `androidboot.hardware.platform=sm7150`, but `ro.board.platform=sm6150` — several names for one chip, so match on `ro.hardware=sunfish` |
| Vendor | **LineageOS 23.2** (`ro.vendor.build.version.sdk=36`), flashed by the kit (`vendor-los232.img`) |
| Stock reference | `google/sunfish/sunfish:13/TQ3A.230805.001.S2/12655424:user/release-keys`, patch 2023-08-05, `ro.vndk.version=33` — source of the boot-header values |
| A/B | yes (`androidboot.slot_suffix`) |
| Dynamic partitions | genuine `super` (launched on Android 10), not sargo's retrofit |
| Storage | **UFS**: `/dev/sd*`, by-name at `/dev/block/platform/soc/1d84000.ufshc/by-name/` |
| boot partition | 64 MB, **is** recovery (`BOARD_USES_RECOVERY_AS_BOOT`); keep the stock boot.img |
| fstabs | split by purpose: `fstab.persist`, `fstab.postinstall`, **`fstab.sm7150`** (the SoC one, *not* `fstab.sunfish`); no `dsp` partition — DSP images live in the modem partition at `/vendor/firmware_mnt/image/` |
| Vendor modules | `init.insmod.sunfish.cfg` names 48; Google's stock vendor ships 44, /e/OS 13's 42, LineageOS 23.2's 41 |

## Kernel

- **Tree:** LineageOS `android_kernel_google_msm-4.14`, branch `lineage-23.2`,
  SRCREV `28f9290ae067` (the revision LineageOS 23.2's `build-manifest.xml`
  names), **4.14.357-openela**. Pre-GKI → Tier B. The device-specific
  `android_kernel_google_sunfish` repo was abandoned at lineage-18.1 / 4.14.212.
- **Config base:** the `.config` extracted from LineageOS 23.2's shipped kernel
  (`IKCFG_ST` in its standalone `boot.img`), not `sunfish_defconfig` — theirs has
  `DEBUG_FS=n` with `TRACING=y` (kmi-crc-matching.md § Step 1 — get the vendor's
  real config, not its defconfig). With that base the diff against LineageOS is 37
  symbols, all ours. `KERNEL_LOCALVERSION` handling makes vermagic match LineageOS
  byte for byte (`4.14.357-openela-g28f9290ae067 SMP preempt mod_unload
  modversions aarch64`). `LUNEOS_KERNEL_FRAGMENT ?= "1"` is the baseline switch.
- **Toolchain: Google Clang r416183b, not OE's GCC.** With GCC every TrustZone call
  failed (`scm_call failed with error code -1` ×44, `QSEECOM: Failed to get QSEE
  version info -19`) and took PIL, the zap shader, the GPU and the display with it;
  `drivers/soc/qcom/scm.c`'s arm64 entry is register-pinned inline asm with `__asmeq`
  (kmi-crc-matching.md § Step 4 — the compiler). Point `GKI_CLANG_DIR:sunfish` at r416183b.
- **LTO and CFI stay on, as `sunfish_defconfig` sets them.** Turning them off to
  match Google's stock IKCONFIG broke LineageOS's CFI-built modules
  (`snd_event_dlkm: Unknown symbol __cfi_slowpath`; kmi-crc-matching.md § Step 2 — read
  the failure correctly).
- **Poison options:** `FANOTIFY` and `CGROUP_DEVICE` move the CRC of 8158 of 12823
  exported symbols between them; both stay on (`CGROUP_DEVICE` is used by 7 units
  in the shipped rootfs). Measurement and analysis: kernel-config.md § What the
  two sunfish poisoners change.
- **Module strategy: build all 41 and overlay them.** Ours match by construction.
  `rdbg.ko` had been off for a GCC-only `-Werror=designated-init` the Clang build
  never sees; `CONFIG_MSM_RDBG=m` is back on (zero CRCs move), so the overlay
  covers all 41 and no prebuilt vendor module loads. Kit images up to rev 9 carried
  40. Even a CRC-verbatim build (LineageOS's config exactly, no LuneOS delta) fails
  5 of the 41 prebuilts:

  ```
  FAIL incrementalfs.ko: 29/175   FAIL q6_dlkm.ko: 3/132   FAIL rdbg.ko: 3/36
  FAIL wglink_dlkm.ko: 3/53       FAIL wlan.ko: 7/395
  ```

  so dropping the poison options would not make the prebuilts usable either; the
  gate's "41 would fail" is informational for modules that are never loaded.

  | Where | What |
  |---|---|
  | `sunfish.conf` | `KERNEL_SPLIT_MODULES = "0"` + `ANDROID_EXTRA_INITRAMFS_IMAGE_INSTALL = "kernel-modules"` — modules ride in the boot image |
  | `init.sh` | `mount_kernel_modules()` stages `/lib/modules/$(uname -r)` into the rootfs before `switch_root` |
  | `mount-android.sh` | `overlay_kernel_modules()` binds ours over `/android/vendor/lib/modules`, keeping the vendor's `modules.load`/`dep`/`softdep` so `init.insmod.sh` loads them in the vendor's order |

  Cost: initramfs 6.6 → 13.4 MB. Packaging traps (`KERNEL_SPLIT_MODULES = "0"` is
  mandatory under LTO; `MODULE_TARBALL_DEPLOY` makes a dependency loop):
  kernel-modules.md § Packaging traps.
- **Other config:** `BT_BREDR` and `BT_LE` spelled out (kernel-config.md § Fragment
  traps). `CONFIG_COMPAT_VDSO`
  off (no arm32 cross toolchain in the sysroot), `CONFIG_CC_WERROR` off.
- **dtc:** `DTC_EXT` and `DTC_FLAGS=-@` are both mandatory. The in-tree dtc 1.4.4
  cannot parse the overlay sugar these dtsi files use (`&thermal_zones {` at the top
  level of a `/plugin/`), and the base dtb must carry `__symbols__` for the stock
  dtbo overlays.
- **Cmdline:** the bootloader drops arguments it does not recognise, so anything
  LuneOS needs goes in `CONFIG_CMDLINE` (kernel-config.md § The kernel command
  line); `KERNEL_DEBUG_BOOT_TO_ADB = "1"` builds the debug shell's flag in.

### Rejected paths

- **Matching the /e/OS 13 vendor.** The phone arrived on /e/OS 13 (LineageOS 20
  based); its modules carry `vermagic=4.14.336-gfe61ffb52659`, the head of
  `lineage-20`, with no `+`/`-dirty` (all 42 identical). Pinning that revision
  fixed `module_layout`; the `lineage-22.2` tip (4.14.355) had scored 42 of 42
  failing. Retargeted to LineageOS 23.2 because it is maintained and its build
  publishes the kernel revision, shipped config and vendor modules, so it can be
  reproduced exactly. The trade: the device must run the LineageOS 23.2 vendor,
  which the kit now flashes.
- **Force-loading the prebuilt modules** (`CONFIG_MODULE_FORCE_LOAD`, a host-side
  pre-start hook) — superseded by building them. What that round found on sunfish:
  `/sys/kernel/boot_adsp/boot` (the cfg's `enable|` line that starts the ADSP) is
  created by `adsp_loader_dlkm.ko`; `incrementalfs.ko` is shipped but not in the cfg
  and failed with `Exec format error`; `=m` symbols in the defconfig predicted audio on
  a device with no ALSA card (kernel-modules.md § Loading a prebuilt vendor set from
  the host).

## Boot image

Header v2, pagesize 4096, kernel 0x00008000, **ramdisk 0x02000000**, tags
0x00000100, dtb 0x01f00000 (one FDT, 425,348 B in stock), `Image.lz4-dtb`,
os_version `0x1a000178` (13.0.0 / 2023-08, matching stock). Stock Google's image
says ramdisk 0x01000000; the recipe uses `BoardConfig-common.mk`'s 0x02000000,
which LineageOS builds with, because the LTO + CFI kernel does not fit under 16
MiB. Tags follow the stock image (the board file says 0x01E00000).

`sunfish_check_boot_window` (a `do_deploy` postfunc) fails the build if the kernel
runs into the ramdisk address — a build-time invariant; on a header-v2 image loaded
by ABL the window may not bind at all (boot-images.md § The kernel/ramdisk window —
a build-time invariant). The current kit image: kernel section 21,163,040 B,
12,358,624 B of headroom (read `log.do_deploy*` in time order: yocto.md § Build failures
worth remembering).

The **dtbo partition stays stock** (soc-qualcomm.md § Header v0/v1 and appended device trees):
the eight `sm7150-sunfish-*` overlays select by board-id, and the panel coming up is the
evidence. If it ever fails,
build `dtbo.img` from this tree (needs AOSP `mkdtimg`, not packaged by OE).

## Vendor and GSI

LineageOS 23.2 vendor (SDK 36) → Halium 16 `halium_arm64` GSI; gbinder `ApiLevel` resolves
to 36 at boot. The stale baked-in 32 is the suspected cause of the NFC failure that
hal-userspace.md § Before blaming AIDL uses as its example. The vendor image is
built by `extract-vendor.sh` from a LineageOS OTA zip (`payload_extract.py` on
`payload.bin`); on a newer nightly, re-check the kernel revision in its
`build-manifest.xml` and re-pin the recipe, or the modules will not match.

## Yocto

Layer `meta-smartphone/meta-google`, `MACHINE=sunfish`; rootfs `MACHINE=halium-arm64`.

| Recipe / file | Role |
|---|---|
| `conf/machine/sunfish.conf` | boot image only; module-overlay variables above |
| `recipes-kernel/linux/linux-google-sunfish_git.bb` + `luneos.cfg`, `lineage-config` | kernel (Clang, LineageOS config base, boot-window check) |
| `recipes-core/android-system/.../stubbed-services` (sunfish) | stub list, below |

## Install

The kit flashes `boot`, `userdata` and the LineageOS 23.2 `vendor` (from **fastbootd**,
after Google's factory image: soc-qualcomm.md § Install and recovery). Ship and flash the boot image *and* the rootfs together: the boot
image stages the modules, but `overlay_kernel_modules()` lives in the rootfs's
`mount-android.sh` — a new boot image over an old rootfs stages modules nothing
uses.

## Subsystem notes

- **firmware_mnt:** `mount-android.sh` once read only the first fstab glob match
  (`fstab.persist`), so `/vendor/firmware_mnt` was never mounted,
  PIL failed for modem, cdsp, venus, npu and ipa_fws (`Initializing image
  failed(rc:-5)`), the zap shader never loaded, and surface-manager aborted in a loop on
  a black screen (connectivity.md § Modem failures on the Android side).
- **`vendor.all.modules.ready`** is set unconditionally by `init.insmod.sunfish.cfg`
  (kernel-modules.md § The vendor_dlkm set).
- **`bad ioctl: -1072934383`** (60,304 in one boot) = `0xc00c5211` =
  `_IOWR('R', 17, 12)`: fastrpc `FASTRPC_IOCTL_GET_DSP_INFO`, which the vendor's
  `adsprpcd` calls and the older in-kernel `adsprpc` does not implement. A symptom of
  the `adsprpcd` restart loop, not a cause; fixing the ADSP brings it to near zero.
- **Stubbed** (`stubbed-services.d/sunfish`): `pixelstats-vendor`,
  `wait_for_strongbox` (exit — init waits on it in late-fs), the Titan M
  rebootescrow HAL, `mm-pp-dpps`, the SurfaceFlinger configstore HAL,
  `diag_mdlog` (exit), `ssr_diag`, `storaged`, and the **USB gadget HAL** (124 SIGABRTs in ten minutes unstubbed;
  hal-userspace.md § Stubbing a service vs not starting it).
- **Not stubbed: the health HAL.** `gnss_service` polls for `IHealth` once a second
  forever (621 `Could not find ... IHealth/default` in ten minutes when stubbed), and
  the vendor rc has no `interface` line, so only the real HAL satisfies it.
- **Atlas's db8 "invalid wildcard"** (`org.webosports.app.atlas*`, 5 permission
  files rejected) is real — db8 accepts `*` only after a dot; regression from Atlas
  `0e8eb08` — but does not stop Atlas launching: sargo rejects the identical file
  and runs Atlas.

## The 20261202 kit (Dec 2026)

Reported on 3 Dec 2026: `sunfish_20261202` stays on the Google logo, no adb, where
`sunfish_20261116` worked. **Not diagnosed**: no logs from the failing boot yet. What a
comparison of the two kits showed:

- **Boot image:** same kernel source and toolchain, identical header and cmdline, still one
  gzip ramdisk. Only `/init`, a rebuilt `wlan.ko`, and the dropped `v4l2loopback` differ.
  The `/init` changes that run on a normal boot cannot block here: the recovery handover
  needs `/system/bin/recovery`, which sunfish's ramdisk lacks, and the `.cryptofs` seeding
  only warns on failure.
- **Most of the change is on userdata:** `dummy-netd`, new and enabled on every Halium device
  (meta-webos-ports 422cea4b4, `Restart=always`, ordered before ofono); a udev rule running
  `android-gadget-rebind` on every UDC `change` event (meta-smartphone 9e57e3a40), which could race the
  first gadget bind and would explain "no adb" (a suspicion only); the Halium GSI
  20261108 → 20261116-1; 277 rootfs packages, `luneos-device-config` r27 → r45 with the
  `41-sim-hotplug` and `45-vowifi` generators.
- The installer was rewritten: it boots `boot-los232.img` to reach fastbootd for `vendor`,
  then flashes LuneOS's boot and userdata.
- Ruled out: the `/vendor` oem fallback (returns when vendor is mounted), the old-kernel
  coredump unit (< 3.12 only), `vendor-los232.img` (same file in both kits).
- This session's bluejay findings mostly do not apply: no `vendor_boot` to chain behind,
  no `MODPROBE_PATH` on 4.14, Adreno not Mali. What does: get the failed boot's record
  first. Its journal is on userdata (`/var/log/journal`); `fastboot boot` the kit's
  `debug/boot-sunfish-luneos-initrd-shell.img` and run `collect-logs.sh`. `adb devices`
  showing `unauthorized` would mean LuneOS and adbd run and only the UI is stuck.
- The debug shell now gets **NCM** when RNDIS and ECM are missing, as on sunfish's
  msm-4.14 (meta-smartphone cc363652f), so telnet works there.

## Open issues

- Wifi, audio, sensors and BT with the module overlay (rev 8+) — not recorded.
  Checks after the next flash:

  ```sh
  dmesg | grep -iE 'disagrees about version|Unknown symbol'   # expect nothing
  lsmod | wc -l                                               # expect ~40
  dmesg | grep -i 'mount-android: overlaid'                   # the bind-mount
  journalctl -b | grep -i "gbinder ApiLevel"                  # expect 36
  ```
- Camera: VINTF registration. Fingerprint: the HAL never starts.
- Display-manager/compositor desync: random locking, unreliable power button.
- **ofono 2.19 SEGV** right after the SIM file reads (`Requested file structure
  differs from SIM: 6fb7`), restarting every nine seconds; no backtrace because
  `systemd-coredump` is disabled on the device.
- NFC: retest at the corrected `ApiLevel`.
- The 20261202 kit not booting (§ The 20261202 kit).

## Sources

- https://github.com/LineageOS/android_kernel_google_msm-4.14 (`lineage-23.2`)
- https://wiki.lineageos.org/devices/sunfish/
