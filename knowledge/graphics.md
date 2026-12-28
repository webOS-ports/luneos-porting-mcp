# Graphics and Display

How LuneOS draws through vendor GPU blobs: libhybris fixes, Mali, the display smoke test, DRM master, the Wayland socket split and browser scaling.

Symptom-first triage for a black or frozen screen is in debugging.md § Stage 3; GPU and display node permissions come from the vendor's ueventd (hal-userspace.md § udev rules from the container's own ueventd files).

## libhybris fixes discovered on real bring-ups

| Fix | Why | Where |
|---|---|---|
| Android 16 TLS adaptation | TLS abort in every `getprop`/`setprop` on the 16 GSI | TheKit's adaptation, carried on `Herrie82/libhybris` branch `herrie/android16-tls` |
| `/vendor/lib{,64}/egl` added to the linker's default LD paths | GPU driver otherwise not found | same branch |
| `MADV_WIPEONFORK` made non-fatal | `/init` aborts on kernels < 4.14 (sargo's 4.9) | `hybris-patches` `herrie/h16-fixes` |
| Patch 0004 (mindphone): functional `__system_property_find`, `wait`, `read_callback` hooks | they were stubbed (NULL / false / unhooked), breaking property waits | layer + device |
| Patch 0003 (mindphone): q linker missing legacy `StaticTlsLayout::finish_layout` | headers<16 builds | layer + device |

The A12+ ashmem trap (`/dev/ashmem<boot_id>` must exist on the host, or the HIDL composer's
command queue is never created) is in debugging.md § 2.4 Read the container's logcat; it applies to bluejay/panther and
every other A12+ GSI.

## Mali under libhybris

- **Proven in production: Valhall G57/G68** (Volla X23/Quintus/Tablet, FuriPhone FLX1,
  Jolla C2) with A12/A13 blobs.
- **Unproven: big-Valhall G77/G78/G710** (Exynos 2100/2200, Tensor). Nobody has run
  libhybris on a Tensor device — LuneOS would be first.
- **Patch set to carry from day one.** State of `Herrie82/libhybris`
  `herrie/android16-tls` @ `032a289a`:
  - PR #543 / #575 — TLS workaround for A12+ Mali blobs. **NOT in the fork.**
    Still open upstream; Ubuntu Touch, Sailfish, Droidian and FuriLabs ship it.
    Carried in-layer as meta-android `libhybris/0007-hooks-hook-MEOW_get_tls_meow_offset-*.patch`.
  - PR #601 — queueBuffer skip → tearing fix. **Already merged** (`9928c40`).
  - PR #594 + qt5-qpa-hwcomposer-plugin PR #104 — present-fence / buffer-slot.
    libhybris side **already merged** (`f6202e9`); the qt5-qpa side still needs checking.
  - FuriLabs 4a42d42 — WaylandNativeWindow buffer-thrash crash. Not audited.

- **`--enable-mali-quirks` was OFF for every halium machine**, which is the trap:
  the Mali quirk code is all inside `#ifdef MALI_QUIRKS`, and `configure.ac`
  defaults it to `no`. So even the mali-hist-dump commits that *are* in the fork
  (`8792ddc`, `e1d645d`, `417861a`, `31fb3fb`) were compiled out, and PR #543's
  hook would be too. Now in `EXTRA_OECONF` in `meta-android/…/libhybris_git.bb`.
  Inert on non-Mali devices — the hooks only fire when a Mali blob asks.

- **Symptom to recognise** (MP01, Mali-G57, A12 blobs, driver
  `/vendor/lib64/egl/libGLES_meow.so`): compositor SIGSEGVs ~1s after
  `exec surface-manager -platform hwcomposer`, stack
  `libhybris eglInitialize` → `android::egl_display_t::initialize` → **libc**,
  and `si_addr` is **ASCII text** (here `0x74695773656d6140`, `"@amesWit"`).
  A string fragment used as a pointer means the thread pointer was clobbered,
  not a null deref. `libGLES_meow.so` hunts for its pthread TLS slot by scanning
  from the thread pointer; that works on bionic, cannot work on glibc, so it
  falls back to `TLS_SLOT_OPENGL` — which it also uses for something else.
- **Plan B (blob-free):** postmarketOS boots bluejay with panel+touch on a near-mainline
  6.18 kernel via simpledrm (gs101-mainline); Mesa panfrost supports Valhall-JM and gained
  G68 in Aug 2026 but has no G78 model entry yet — "small mesa patch + GPU DT plumbing"
  away, unaccelerated today.

### Mali in a pid namespace (Waydroid)

`kbase_context_common_init()` stores the caller's global tgid in `kctx->tgid`, then
looks the task up again with `find_get_pid(kctx->tgid)`, which resolves the number in
the *caller's* pid namespace. Inside a container with its own pid namespace (Android
in Waydroid, `PID_NS=y`) the lookup misses, every GPU context fails with `-ESRCH`,
and SurfaceFlinger aborts with "no suitable EGLConfig found":

```
mali 13000000.mali: Failed to get pid pointer for surfaceflinger/12594
mali 13000000.mali: Common context initialization failed error = -3
```

The LuneOS compositor runs outside a namespace and is unaffected. Fix: take
`current->group_leader` (the same task, no lookup) and ship the rebuilt module as a
vendor_dlkm override (kernel-modules.md § The vendor_dlkm set). The rebuilt module
keeps the stock interface, so check its imported and exported CRCs, vermagic and
`depends=` against the vendor's `.ko` before shipping it.

| Device | Driver | Source | Status |
|---|---|---|---|
| q25 (MT6789) | r32p1 `mali_kbase_mt6789.ko` | kernel tree, `drivers/gpu/mediatek/gpu_mali` | fixed (meta-zinwa `0004`); Waydroid reached `sys.boot_completed` |
| bluejay (gs101), A16 bp4a and A12 SD2A | Google's `mali_kbase.ko`, **`gpu_dvfs_kctx_init()`** (Pixel DVFS code, not `kbase_context_common_init`) | vendor module, no source used | `find_get_pid(tgid)` + `get_pid_task()` with **no NULL check**: a kernel oops at `gpu_dvfs_kctx_init+0x48/0x50` on the first GPU client, a reset every ~32 s, rather than `-ESRCH`. Binary patch of one instruction, the tgid load becomes `mov w0, #1` (the container's init): bp4a file offset `0x9cae4` (`ldr w0,[x9]`), SD2A `0x61f10` (`ldr w0,[x8]`), applied only to the known sha256 (meta-smartphone ad7a20179 initramfs, 0d9d2fce8 `vendor_dlkm`); A12 fix confirmed on hardware (round 7 reached the UI) |
| bluejay, Android 16 CP1A.260405.005 and Android 17 CP4A.261105.040.A1 / CP4A.261205.008.B2 | same `gpu_dvfs_kctx_init()` | vendor module in `vendor_dlkm` | each factory build ships its own `mali_kbase.ko`, so each needs its own sha256 entry in `VENDOR_DLKM_PATCHES`; without one the module stays stock and the kernel oopses at the first GPU context (about 20 s into every boot on CP1A before its entry). On both CP4A builds the instruction is `ldr w0,[x9]` at `gpu_dvfs_kctx_init+0x34`, file offset `0x98ec8` (meta-smartphone c44b8a2db); on CP1A file offset `0x98aac` |
| panther (gs201), Android 17 cp2a.260705.006 | same sequence: `ldr w0,[x9]` at `+0x34`, the two calls, then `ldr x9,[x8,#0x838]` on the result | `vendor_dlkm` | file offset `0xacd84` (791d70a02); not seen on hardware here |
| tegu (zumapro), Android 17 CP3A.261005.005 | same bug | `vendor_dlkm` | `.text 0x6ec80`, file offset `0xadaf8`, sha256 `ca86b7ba…` → `3d42ae3b…` (5d41adedd); the compositor runs on the phone |
| tokay (zuma) | same bug | bp3a.251105.015: `vendor_kernel_boot` **only**, so the initramfs patches it (file offset 688732, `764e5238…` → `e2f846ec…`); cp3a.261005.005: `vendor_dlkm`, byte for byte tegu's module | host-side only, never seen oopsing on a Pixel 9 |
| brax3 (MT6835) | r38p1 `mali_kbase_mt6835.ko` | **out of tree**: BaseOS `vendor/mediatek/kernel_modules` (`gpu/mt6835` → `gpu_mali/mali_valhall/mali-r38p1`) | same code, fixed (meta-brax `0001`); host-side only |

Spot it without source: the stock `.ko` imports `find_get_pid` and `pid_task` and
contains the string `Failed to get pid pointer`. A second `find_get_pid(kctx->pid)`
in the OOM notifier only names the task in a log line (`[null task]` on a miss) and
needs no fix. The vendor may add its own lookups on top (bluejay's DVFS code above), so
patch where the oops points rather than only where the string is. Where the driver lives
decides how the patch gets in: on Android 12 bluejay it is in `vendor_boot` and the
initramfs loads it, so the initramfs patches it in `/lib/modules` first; on Android 16 it is
in `vendor_dlkm`, so `mount-android.sh` bind-mounts a patched copy, and `lxc-config` must
share `/vendor_dlkm` with `rbind`, or the container loads the stock file. **Every Tensor Pixel checked so far has the bug, and every factory build needs its own table entry**: on a new build, compare the module's sha256 with the table before the first boot, find `gpu_dvfs_kctx_init` and patch the tgid load at `+0x34`. `mount-android.sh` copies the module to `/run`, writes the 4 bytes, checks the result's sha256 and bind-mounts it over `/vendor_dlkm/lib/modules/<file>`; an unknown or already patched file is left alone. The table is fed to `read` with `printf`, not `echo`: dash's `echo` decodes the `\040\000…` escapes itself, so under a dash `/bin/sh` every entry failed its sha check (LuneOS's `/bin/sh` is bash, so no device was affected). Droidian solves the same problem in its ACK kernel for the Q25 with a
gki_quirks `find_get_pid` hook instead (device-q25.md § Kernel).

## The display smoke-test ladder (SFOS HADK/hadk-hot)

Isolate layers bottom-up with the libhybris test binaries, compositor stopped first (<https://github.com/mer-hybris/hadk-faq>):

1. `EGL_PLATFORM=hwcomposer test_hwcomposer` (as root). A spinning rectangle = EGL + gralloc + composer blobs work under the hybris linker. Segfault → `strace` or `gdb test_hwcomposer` → `bt full`. Runs-but-black → gralloc/copybit.
2. `EGL_PLATFORM=hwcomposer qmlscene -platform hwcomposer main.qml` adds the Qt QPA hwcomposer plugin. Tuning: `QPA_HWC_IDLE_TIME=5`, `QPA_HWC_BUFFER_COUNT=3`; black backgrounds inside working apps → `QT_OPENGL_NO_BGRA=1`.
3. Only then the full compositor.

**surfaceflinger as a bisect oracle:** run the GSI's own `/system/bin/surfaceflinger` (A11+: also `ANDROID_ROOT="/system" /system/bin/bootanimation`). If it renders, kernel + blobs + gralloc/composer are good and the fault is in hybris/QPA; if not, fix the Android side first.

## Charger-mode boots and DRM master

A MediaTek device that is never truly off boots with `androidboot.bootreason=usb` whenever a cable is attached; `init.halium.rc` then starts `/system/bin/charger`, which takes DRM master and never gives it back (`lsof | grep card0`). `start-android-hals.sh` stops it via `DISPLAY_CONFLICT_MATCH` — but there are two copies of that script (`meta-android` and `meta-luneos`; the `meta-luneos` one ships). Diff the deployed file against both before assuming a fix is in.

## Measuring a wrong-sized or cropped window

Client (web apps): WebAppMgr runs Chromium with `--remote-debugging-port=9998`; `adb forward tcp:9998 tcp:9998`, list pages at `http://127.0.0.1:9998/json` and evaluate `screen`, `innerWidth/Height`, `outerWidth/Height`, `devicePixelRatio`, `visualViewport.scale` and `document.hidden` via `Runtime.evaluate` (measure the page with `hidden:false`). Compositor: a temporary `qWarning` in `WebOSSurfaceItem` on `QWaylandSurface::bufferSizeChanged/destinationSizeChanged/sourceGeometryChanged/bufferScaleChanged` and the item's size shows what the client committed against the item; build it from a worktree at the deployed `SRCREV` via a temporary `externalsrc`, push only `libWebOSCoreCompositor.so` from `packages-split/`, and remove the `externalsrc` before building an image. If the compositor side is consistent, the crop is inside Chromium (found on mp01; see device-mp01.md). Screenshots: `luna-send -n 1 luna://com.webos.surfacemanager/captureCompositorOutput '{"output":"/tmp/x.png","format":"PNG"}'` or `/media/internal/screencaptures/`, both in panel orientation.

## Wayland socket / XDG_RUNTIME_DIR split

Root cause of "QML apps won't launch" and webapp-mgr/maliit wayland failures: the
compositor keeps its wayland socket in `XDG_RUNTIME_DIR=/tmp/luna-session`
(surface-manager.env), but apps inherit `XDG_RUNTIME_DIR=/tmp/xdg` from
DefaultEnvironment (webos-global.conf) — and `/tmp/xdg` is pulseaudio's dir, claimed
0700, so the two cannot simply be merged (wayland clients get EACCES). `qml-runner` dies
with "Failed to create wl_display" → every QML app defunct. The bridge is a
`/tmp/xdg/wayland-0 → /tmp/luna-session/wayland-0` symlink, which kept getting wiped
(compositor restarts, `/tmp/xdg` recreated by pulse, boot timing).

**Durable fix: `wayland-xdg-link.service`** — a tiny always-on watcher (`Type=simple`,
`Restart=always`) that re-links every 2 s. Deliberately **not** a systemd `.path` unit:
`PathExists` stays true, so a oneshot re-triggers in a loop and hits the start limit.
Verified: symlink removed → restored in <3 s; compositor restart → Phone launches. The
watcher is not in meta-luneos, so the per-service `XDG_RUNTIME_DIR` env files for
webapp-mgr/maliit are still what the layer ships; they become redundant once it is.

**maliit-server and webapp-mgr abort instead of exiting when the Wayland socket disappears**
("The Wayland connection broke…" → SIGABRT), so each compositor restart leaves their
coredumps behind (found on sargo; device-sargo.md § Idle health).

## Browser (Atlas) UI scaling

No LuneOS-side configuration fixes a tiny Atlas browser chrome. `webapp-mgr.sh` passes
`--force-device-scale-factor` (from `com.webos.surfacemanager.devicePixelRatio` via configd)
and `run_browser_shell` passes none; adding it does not help, because browser_shell exposes
the factor as a real DPR and resizes its window into CSS units, so the surface disagrees
with luna-surfacemanager and is **cropped**. `--force-device-zoom-level` is silently
ignored. Both fixes belong in Atlas: `document.documentElement.style.zoom` for layout, and
collapsing the fixed-width toolbar while the address bar is focused (measurements on sargo:
device-sargo.md). The zoom value should be **per-device and declared, not derived** —
Calendar, the Enyo apps and Atlas each rejected a "natural" density/160 ratio. Ubuntu
Touch's DeviceInfo registry (`/etc/deviceinfo/devices/<device>.yaml`, a per-device
`GridUnit`; https://docs.ubports.com/en/latest/porting/configure_test_fix/device_info/index.html)
and Droidian's overridable generated notch JSON
(`/usr/lib/droidian/device/phosh-notch/halium.json`) are the same declared-data, Tier 0→2
shape. An env var exported in `run_browser_shell` never reached the process while a flag
in the same edit did — verify before relying on env vars there.
