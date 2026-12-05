# Windhawk: Windows 11 Multi-Monitor OSD

> [!NOTE]
> This mod is currently awaiting review for the official Windhawk mods gallery ([ramensoftware/windhawk-mods#8376](https://github.com/ramensoftware/windhawk-mods/pull/8376)). In the meantime, it is fully usable via [manual installation](#installation-manual--development-testing) below.

<img src="./docs/screenshot.jpg" alt="Windows 11 Multi-Monitor OSD" width="340" align="left" />

A [Windhawk](https://windhawk.net/) mod for Windows 11 that displays the native **"Indicators from keyboard actions"** On-Screen Display (volume, brightness, keyboard brightness, mute, airplane mode, camera privacy, etc.) on **all connected monitors simultaneously**.

Windows 11 currently only shows these indicators on the primary monitor and only allows choosing their position (`Bottom center`, `Top left`, `Top center`) on that single screen.

<br clear="left"/>

## Features (v1.0-rc6)

- **Per-monitor include/exclude filter (optional):** Exclude or include specific monitors by comma-separated monitor numbers ordered left-to-right, then top-to-bottom (e.g. `1, 2` or `2,3`), applying to all monitors including the primary monitor.
- **Show on all monitors:** Mirrors the native Windows 11 OSD live onto every secondary display (or the selected target display).
- **100% native UI & animations:** Preserves Windows 11's Fluent design, Light/Dark themes, High Contrast mode, Lottie animated icons, and fade animations via GPU-composited DWM live thumbnails.
- **All keyboard-action indicators:** Verified working across volume, screen brightness, mic/mute control, and supported for keyboard brightness, airplane mode, camera privacy, and text indicators.
- **Follows Windows Settings:** Automatically respects `Settings → System → Notifications → Indicators from keyboard actions → Position of on-screen indicators` (`Bottom center`, `Top left`, `Top center`).
- **Per-monitor DPI & taskbar aware:** Scales OSD dimensions and margins for mixed-DPI setups and positions cleanly within each monitor's work area.
- **Shell Z-order band matched:** Injected into `explorer.exe` and creates mirror windows in the same Z-order band (`CreateWindowInBand`) as the native OSD, staying above secondary taskbars, Start Menu, and borderless fullscreen apps without stealing focus or mouse clicks.
- **No private PDB symbols required:** Resilient across Windows 11 cumulative and feature updates.

## Settings

All settings support live reload without restarting `explorer.exe`.

| Setting | Options / Format | Description |
| :--- | :--- | :--- |
| **Display mode** | `All monitors` *(default)*, `Primary + monitor with mouse cursor`, `Primary + monitor with active window`, `Only monitor with mouse cursor`, `Only monitor with active window` | Choose which monitor(s) display the keyboard-action OSD. |
| **Hide on fullscreen monitors** | `false` *(default)* / `true` | Hide the OSD on monitors running a fullscreen video, game, or app (including the primary monitor regardless of **Display mode**). |
| **Monitor filter mode** | `Exclude listed monitors` *(default)*, `Only include listed monitors` | Whether **Filtered monitor numbers** excludes or exclusively includes monitors (applies to all monitors including primary). |
| **Filtered monitor numbers** | Comma-separated numbers, e.g. `1, 2` or `2,3` *(empty = disabled)* | Monitor numbers ordered **left-to-right, then top-to-bottom**. |

## Installation (Manual / Development Testing)

1. Install [Windhawk](https://windhawk.net/) on your Windows 11 machine.
2. Open Windhawk and click **Create a new mod** (bottom-right).
3. Replace the entire editor contents with [`win11-multi-monitor-osd.wh.cpp`](./win11-multi-monitor-osd.wh.cpp).
4. Click **Compile mod** and then **Exit editing mode**.
5. Press your Volume or Brightness keys to see the OSD appear across all monitors.

## Documentation

- [Architecture & Windows 11 Internals](./docs/ARCHITECTURE.md) — How `Windows.Internal.HardwareConfirmator.dll`, `XamlExplorerHostIslandWindow`, Z-order bands, and DWM thumbnail mirroring work.
- [Roadmap & Planned Features](./docs/ROADMAP.md) — Prioritized milestones for v0.3–v1.0 (display modes, fullscreen suppression, per-monitor filtering, Windhawk marketplace polish, and future backlog).
- [Testing & Debugging Guide](./docs/TESTING.md) — How to enable Windhawk debug logs, verify behavior on a multi-monitor Windows 11 machine, and diagnose edge cases.
- [Changelog](./CHANGELOG.md) — Full version history from v0.1.0 through current release candidates.

## Known Limitations

- **Mirrored OSDs are non-interactive:** Only the native OSD on the primary monitor is interactive (for example, clicking the volume icon with the mouse while the OSD is displayed to toggle mute). Mirrored OSDs shown on non-primary monitors are display-only and click-through.

## Related Mods

- [Volume control open location](https://windhawk.net/mods/volume-control-open-location) moves the native OSD window itself to the mouse cursor monitor (or a chosen monitor), keeping it interactive and rendered at native DPI. If you only want a single interactive OSD on the cursor monitor, that mod is a better fit. This mod keeps the **Only monitor with mouse cursor** and **Only monitor with active window** modes so users who also want active-window targeting, **Hide on fullscreen monitors**, or **Per-monitor include/exclude filtering** can manage everything in one mod without running conflicting OSD mods.

## Compatibility

- **OS:** Windows 11 (22H2, 23H2, 24H2, 25H2, 26H2+)
- **Architecture:** `x86-64` (64-bit Windows, including ARM64)
- **Target Process:** `explorer.exe`
- **Tested environment:** This mod has only been reliably tested by the author using Windhawk 1.7.3 on Windows 11 26H2.
