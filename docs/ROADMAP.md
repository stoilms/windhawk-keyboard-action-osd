# Roadmap & Planned Features

v0.1.2 delivers the verified core feature: **showing the native Windows 11 keyboard-action OSD on all connected monitors simultaneously**, automatically matching Windows Settings' position with clean rounded-corner transparency and instant post-show resize sync.

## Implementation Order

### 1. v0.2.0 — Display Mode (`displayMode`) *(Next)*
Add Windhawk Settings UI (`WindhawkModSettings`) with live reload (`Wh_ModSettingsChanged`) supporting:
- **`allMonitors`** *(default)* — Show the OSD on all connected monitors simultaneously.
- **`cursorMonitor`** — Mirror the OSD onto the monitor currently containing the mouse cursor.
- **`activeWindowMonitor`** — Mirror the OSD onto the monitor containing the currently focused foreground window.

### 2. v0.3.0 — Skip Fullscreen Monitors (`skipFullscreenMonitors`)
- Automatically suppress the mirrored OSD on any secondary monitor running a borderless fullscreen video or game (e.g., fullscreen YouTube/Plex/Netflix or a game on monitor 2 while adjusting volume from monitor 1).

### 3. v0.4.0 — Per-Monitor Include / Exclude Filter
- Allow users to exclude or include specific displays (e.g., a small hardware-monitoring screen, drawing tablet, or capture card output) by display number or device name.

### 4. v1.0.0 — Official Windhawk Mod Marketplace Polish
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
