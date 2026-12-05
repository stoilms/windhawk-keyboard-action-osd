# Roadmap & Planned Features

v0.1.2 delivers the verified core feature: **showing the native Windows 11 keyboard-action OSD on all connected monitors simultaneously**, automatically matching Windows Settings' position with clean rounded-corner transparency and instant post-show resize sync.

The following settings and enhancements are planned for future versions (v0.2+):

## Planned Settings (`WindhawkModSettings`)

### 1. Display Mode (`displayMode`)
- **`allMonitors`** *(v0.1.0 default)* — Show the OSD on all connected monitors simultaneously.
- **`cursorMonitor`** — Show/mirror the OSD on the monitor currently containing the mouse cursor (optionally hiding or keeping the primary monitor's copy).
- **`activeWindowMonitor`** — Show/mirror the OSD on the monitor containing the currently focused foreground window.
- **`monitorFilter`** — Allow including/excluding specific monitors by display index or device name (e.g., exclude a side status screen or capture card output).

### 2. Custom Position Override (`positionMode`)
- **`matchPrimary`** *(v0.1.0 default)* — Automatically mirror Windows Settings' `Position of on-screen indicators` (`Bottom center`, `Top left`, `Top center`).
- **Explicit overrides for secondary monitors:**
  - `bottomCenter`
  - `topLeft`
  - `topCenter`
  - `bottomLeft`
  - `bottomRight`
  - `topRight`
- **Custom X/Y pixel or percentage offsets** for fine-tuning placement.

### 3. DPI & Layout Controls
- **`scaleForDpi`** *(default: `true`)* — Toggle whether mirror OSDs scale proportionally to each monitor's DPI or keep exact 1:1 physical pixel size.
- **`respectTaskbarWorkArea`** *(default: `true`)* — Anchor relative to each monitor's `rcWork` (above taskbar) vs. full `rcMonitor` bounds.

### 4. Fullscreen App Suppression
- **`skipFullscreenMonitors`** *(default: `false`)* — Detect when a secondary monitor is running a borderless fullscreen video or game (`GetForegroundWindow` covering `rcMonitor`, excluding shell/desktop windows) and skip showing the mirror OSD on that monitor.

### 5. Compositing & Visual Refinements
- **DirectComposition shared thumbnail backend (`DwmpCreateSharedThumbnailVisual`):** Optional or automatic fallback if any Windows build shows alpha/corner artifacts with standard `DwmRegisterThumbnail`.
- **Opacity-only hide detection:** If a future Windows build keeps the `Hardware Confirmator` HWND visible/uncloaked and only animates XAML opacity to `0`, add optional `HideConfirmatorFinished` / idle-timeout mirror hiding.
- **Official Windhawk Mod Repository submission:** Polish metadata, screenshots, and localization for submission to `ramensoftware/windhawk-mods`.
