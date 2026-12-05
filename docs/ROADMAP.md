# Roadmap & Planned Features

v0.5-rc1 builds on v0.4 by throttling fullscreen window scans while a key is held down and trimming noisy per-sync debug logs.

## Versioning Policy

- Only **major.minor** versions (e.g. `0.3`, `0.4`, `1.0`) are released to `main`, GitHub Releases, and tags (current target milestone: `1.0`).
- Work in progress on feature branches and PRs is tracked as release candidates (`v0.3-rc1`, `v0.3-rc2`, …), and promoted to `0.3` only when ready to merge into `main`.

## Implementation Order

### 1. v0.2 — Display Mode (`displayMode`) *(Verified)*
- Windhawk Settings UI (`WindhawkModSettings`) with live reload (`Wh_ModSettingsChanged`):
  - **`allMonitors`** *(default)* — Show the OSD on all connected monitors simultaneously.
  - **`primaryAndCursorMonitor`** — Show on primary + mirror onto the monitor currently containing the mouse cursor.
  - **`primaryAndActiveWindowMonitor`** — Show on primary + mirror onto the monitor containing the currently focused foreground window.
  - **`onlyCursorMonitor`** — Show only on the monitor currently containing the mouse cursor (cloaks primary OSD via `DWMWA_CLOAK` when cursor is on a secondary monitor).
  - **`onlyActiveWindowMonitor`** — Show only on the monitor containing the currently focused foreground window (cloaks primary OSD via `DWMWA_CLOAK` when active window is on a secondary monitor).

### 2. v0.3 — Hide on Fullscreen Monitors (`skipFullscreenMonitors`) *(Verified)*
- Automatically hide the OSD on **any** monitor (including the primary monitor, regardless of the Display mode setting) currently running a borderless fullscreen video or game (e.g., fullscreen YouTube/Plex/Netflix or a game on monitor 2 while adjusting volume from monitor 1), using Z-order window scanning so unfocused fullscreen monitors are also detected.

### 3. v0.4 — Per-Monitor Include / Exclude Filter *(Verified)*
- Allow users to exclude or include specific monitors using comma-separated spatial monitor numbers (`1, 2, 3` ordered left-to-right, then top-to-bottom; whitespace around commas ignored).
- Supports **`exclude`** *(default)* and **`include`** filter modes (empty list disables filtering), enforced across all monitors including the primary monitor regardless of Display mode.

### 4. v0.5 — Performance & Logging Polish *(In progress: v0.5-rc1)*
- Throttle per-monitor `EnumWindows` fullscreen scans (~400 ms cache while the OSD remains visible; immediate fresh scan on initial show, display change, and settings change).
- Trim noisy per-sync `Wh_Log` messages while preserving lifecycle, monitor layout, and error logs.

### 5. v1.0 — Official Windhawk Mod Marketplace Polish *(Next)*
- Update `@github` metadata to profile URL (`https://github.com/stoilms`), confirm final `@id`/`@name`, add MIT `LICENSE`, and add screenshots/metadata for submission to `ramensoftware/windhawk-mods`.
- Complete remaining pre-1.0 verification checks in [TESTING.md](./TESTING.md).

---

## Future Backlog

### Position Override (`positionMode`)
- **`matchPrimary`** *(default)* — Automatically mirror Windows Settings' `Position of on-screen indicators` (`Bottom center`, `Top left`, `Top center`).
- **Explicit overrides for secondary monitors:** `bottomCenter`, `topLeft`, `topCenter`, `bottomLeft`, `bottomRight`, `topRight`, plus optional custom X/Y margin offsets.

### Mirror Opacity & Scale
- Optional opacity (e.g., 25%–100%) and scale percentage overrides for mirrored secondary monitor OSDs.

### Compositing & Platform Resilience
- **DirectComposition shared thumbnail backend (`DwmpCreateSharedThumbnailVisual`):** Optional or automatic fallback if a future Windows build shows alpha/corner artifacts with standard `DwmRegisterThumbnail`.
- **Opacity-only hide detection:** If a future Windows build keeps the `Hardware Confirmator` HWND visible/uncloaked and only animates XAML opacity to `0`, add optional `HideConfirmatorFinished` / idle-timeout mirror hiding.
