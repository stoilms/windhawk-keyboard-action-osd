# Changelog

All notable changes to **Windows 11 Multi-Monitor OSD** (`win11-multi-monitor-osd`) are documented here.

## Unreleased / Release Candidates (targeting `v1.0`)

### `v1.0-rc6` — 2026-12-05 ([PR #11](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/11))
- Replaced timed worker-thread waits in `Wh_ModInit` and `Wh_ModUninit` with unbounded waits (`WaitForMultipleObjects` / `WaitForSingleObject(..., INFINITE)`) and added `ShutdownWorkerThread()` with a `WM_QUIT` fallback so the mod cannot unload while the worker thread is still running.
- Added a **Related Mods** section to both the mod and repository READMEs linking to [Volume control open location](https://windhawk.net/mods/volume-control-open-location) and explaining why all 5 display modes are kept, plus clarified that "Primary" refers to the monitor hosting Windows' native OSD.
- Included `<windhawk_utils.h>` and migrated to `WindhawkUtils::SetFunctionHook` and `WindhawkUtils::StringSetting::make`.
- Switched `GetWindowTextW` to `InternalGetWindowText` in `IsHardwareConfirmatorWindow` to avoid blocking cross-thread `WM_GETTEXT` calls inside hooks.
- Added `SetThreadDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)` on `WorkerThreadProc`.
- Registered window classes with the mod's own `HINSTANCE` (`GetModInstance()`), checked `RegisterClassExW` return values, and conditionally unregistered classes on exit.
- Called plain Win32/DWM APIs on mirror and post-unhook teardown paths, cached the `ConfirmatorPosition` `PositionIndex` registry value once per OSD show, and removed redundant fallback macros.

Updated [ramensoftware/windhawk-mods#8376](https://github.com/ramensoftware/windhawk-mods/pull/8376)

### `v1.0-rc5` — 2026-12-05 ([PR #10](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/10))
- Removed the hardcoded version suffix from the `Wh_ModInit` initialization log.
- Removed the redundant `// @architecture arm64` directive (in Windhawk, `@architecture x86-64` already covers both AMD64 and ARM64).

Submitted to Windhawk mods gallery in [ramensoftware/windhawk-mods#8376](https://github.com/ramensoftware/windhawk-mods/pull/8376)

### `v1.0-rc4` — 2026-12-05 ([PR #9](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/9))
- Updated the Apache-2.0 license copyright line to `Copyright 2026 Stoil M. Stoilov`.
- Refined `README.md` layout (smaller left-aligned screenshot with wrapped intro text and trimmed duplicate sections).

### `v1.0-rc3` — 2026-12-05 ([PR #9](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/9))
- Split the mod description's **Features** section into separate **Features** and **Settings** sections.
- Embedded `docs/screenshot.jpg` in both the mod description and repository `README.md`.
- Trimmed personal profile links from the mod description's **Links** section while keeping them in `@twitter` / `@homepage` metadata.

### `v1.0-rc2` — 2026-12-05 ([PR #9](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/9))
- Renamed the mod to **Windows 11 Multi-Monitor OSD** (`win11-multi-monitor-osd`) and repository to `windhawk-multi-monitor-osd`.
- Switched the license to `Apache-2.0` with a root `LICENSE` file.

### `v1.0-rc1` — 2026-12-05 ([PR #9](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/9))
- Initial Windhawk Mod Marketplace polish: updated `@github` to profile URL (`https://github.com/stoilms`), added `@twitter` (`https://x.com/stoilms`) and `@homepage` (`https://stoilms.com/`), and refined metadata and documentation.

---

## Earlier Development Versions

### `v0.5` — 2026-12-05 ([PR #8](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/8), developed as `v0.5-rc1`)
- Throttled per-monitor `EnumWindows` fullscreen scans with a 400 ms cache while the OSD remains visible (with immediate fresh scans on initial show, display change, and settings change).
- Trimmed noisy per-sync `Wh_Log` messages while keeping lifecycle, monitor layout, and error logs.

### `v0.4` — 2026-12-05 ([PR #7](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/7), developed as `v0.4-rc1`)
- Added **Monitor filter mode** (`Exclude listed monitors` / `Only include listed monitors`) and **Filtered monitor numbers** (comma-separated spatial monitor numbers ordered left-to-right, then top-to-bottom), applying to all monitors including primary.
- Documented the tested environment (Windhawk 1.7.3 on Windows 11 26H2).

### `v0.3` — 2026-12-05 ([PR #6](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/6), developed as `v0.3.0` → `v0.3-rc1` → `v0.3-rc2`)
- Added **Hide on fullscreen monitors** (`skipFullscreenMonitors`) using per-monitor Z-order window scanning so unfocused fullscreen videos, games, and apps are detected across all monitors including primary.
- Adopted the major.minor + `-rcN` versioning policy.

### `v0.2.0` — 2026-12-05 ([PR #4](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/4), [PR #5](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/5))
- Added live-reloading **Display mode** setting unified into 5 modes (`All monitors`, `Primary + monitor with mouse cursor`, `Primary + monitor with active window`, `Only monitor with mouse cursor`, `Only monitor with active window`), using `DWMWA_CLOAK` to cloak the primary OSD when needed.
- Documented that mirrored OSDs on non-primary monitors are display-only and click-through.

### `v0.1.2` — 2026-12-05 ([PR #1](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/1), [PR #2](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/2))
- Added `MoveWindow` hook and an out-of-context `EVENT_OBJECT_LOCATIONCHANGE` WinEvent hook for `explorer.exe` to prevent initial right-edge clipping on first OSD show.

### `v0.1.1` — 2026-12-05
- Detected the Hardware Confirmator window via its owning thread description (`HardwareConfirmator`) instead of relying solely on the window title.

### `v0.1.0` — 2026-12-05
- Initial Windhawk mod and documentation: mirrors Windows 11's native `XamlExplorerHostIslandWindow` keyboard-action OSD onto secondary monitors using DWM live thumbnails (`DwmRegisterThumbnail`) on band-matched (`CreateWindowInBand`), click-through, per-monitor DPI-aware mirror windows inside `explorer.exe`.
