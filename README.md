# Windhawk: Keyboard Action OSD on All Monitors

A [Windhawk](https://windhawk.net/) mod for Windows 11 that displays the native **"Indicators from keyboard actions"** On-Screen Display (volume, brightness, keyboard brightness, mute, airplane mode, camera privacy, etc.) on **all connected monitors simultaneously**.

Windows 11 currently only shows these indicators on the primary monitor and only allows choosing their position (`Bottom center`, `Top left`, `Top center`) on that single screen.

## Features (v0.1.2)

- **Show on all monitors:** Mirrors the native Windows 11 OSD live onto every secondary display.
- **100% native UI & animations:** Preserves Windows 11's Fluent design, Light/Dark themes, High Contrast mode, Lottie animated icons, and fade animations via GPU-composited DWM live thumbnails.
- **All keyboard-action indicators:** Verified working across volume, screen brightness, mic/mute control, and supported for keyboard brightness, airplane mode, camera privacy, and text indicators.
- **Follows Windows Settings:** Automatically respects `Settings → System → Notifications → Indicators from keyboard actions → Position of on-screen indicators` (`Bottom center`, `Top left`, `Top center`).
- **Per-monitor DPI & taskbar aware:** Scales OSD dimensions and margins for mixed-DPI setups and positions cleanly within each monitor's work area.
- **Shell Z-order band matched:** Injected into `explorer.exe` and creates mirror windows in the same Z-order band (`CreateWindowInBand`) as the native OSD, staying above secondary taskbars, Start Menu, and borderless fullscreen apps without stealing focus or mouse clicks.
- **No private PDB symbols required:** Resilient across Windows 11 cumulative and feature updates.

## Installation (Manual / Development Testing)

1. Install [Windhawk](https://windhawk.net/) on your Windows 11 machine.
2. Open Windhawk and click **Create a new mod** (bottom-right).
3. Replace the entire editor contents with [`keyboard-action-osd-all-monitors.wh.cpp`](./keyboard-action-osd-all-monitors.wh.cpp).
4. Click **Compile mod** and then **Exit editing mode**.
5. Press your Volume or Brightness keys to see the OSD appear across all monitors.

## Documentation

- [Architecture & Windows 11 Internals](./docs/ARCHITECTURE.md) — How `Windows.Internal.HardwareConfirmator.dll`, `XamlExplorerHostIslandWindow`, Z-order bands, and DWM thumbnail mirroring work.
- [Roadmap & Planned Features](./docs/ROADMAP.md) — Settings and enhancements planned for v0.2+ (active/cursor monitor mode, custom per-monitor positioning, fullscreen suppression, DirectComposition fallback, etc.).
- [Testing & Debugging Guide](./docs/TESTING.md) — How to enable Windhawk debug logs, verify behavior on a multi-monitor Windows 11 machine, and diagnose edge cases.

## Compatibility

- **OS:** Windows 11 (22H2, 23H2, 24H2, 25H2, 26H2+)
- **Architectures:** `x86-64`, `arm64`
- **Target Process:** `explorer.exe`

## License

MIT
