# Roadmap & Planned Features

v0.4-rc1 builds on v0.3 by adding per-monitor include/exclude filtering via comma-separated spatial monitor numbers (`1, 2, 3` ordered left-to-right, then top-to-bottom) applied across all monitors including primary.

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

### 3. v0.4 — Per-Monitor Include / Exclude Filter *(In progress: v0.4-rc1)*
- Allow users to exclude or include specific monitors using comma-separated spatial monitor numbers (`1, 2, 3` ordered left-to-right, then top-to-bottom; whitespace around commas ignored).
- Supports **`exclude`** *(default)* and **`include`** filter modes (empty list disables filtering), enforced across all monitors including the primary monitor regardless of Display mode.

### 4. v1.0 — Official Windhawk Mod Marketplace Polish *(Next)*
- Quiet verbose per-sync `Wh_Log` output behind a debug toggle (or trim to key lifecycle events).
- Complete all remaining verification checklist items in [TESTING.md](./TESTING.md) (PositionIndex 1/2/3 live switching, mixed DPI, monitor hotplug/sleep-wake, clean mod disable/re-enable).
- Add screenshots and polished metadata/readme for submission to `ramensoftware/windhawk-mods`.

---

## Future Backlog

### Position Override (`positionMode`)
- **`matchPrimary`** *(default)* — Automatically mirror Windows Settings' `Position of on-screen indicators` (`Bottom center`, `Top left`, `Top center`).
- **Explicit overrides for secondary monitors:** `bottomCenter`, `topLeft`, `topCenter`, `bottomLeft`, `bottomRight`, `topRight`, plus optional custom X/Y margin offsets.

### Compositing & Platform Resilience
- **DirectComposition shared thumbnail backend (`DwmpCreateSharedThumbnailVisual`):** Optional or automatic fallback if a future Windows build shows alpha/corner artifacts with standard `DwmRegisterThumbnail`.
- **Opacity-only hide detection:** If a future Windows build keeps the `Hardware Confirmator` HWND visible/uncloaked and only animates XAML opacity to `0`, add optional `HideConfirmatorFinished` / idle-timeout mirror hiding.
