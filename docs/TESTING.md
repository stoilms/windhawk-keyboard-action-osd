# Testing & Debugging Guide

Use this checklist and debugging workflow when testing new builds or changes on multi-monitor Windows 11 with Windhawk.

## 1. Enabling Mod Debug Logs in Windhawk

1. Open **Windhawk** → click **Windows 11 Multi-Monitor OSD** → **Advanced** tab.
2. Set **Debug logging** to **Mod logs**.
3. Click **Show log output** (opens the live log viewer).
4. Press **Volume Up / Volume Down** or **Brightness Up / Brightness Down**.

### Expected Healthy Log Output (v1.0-rc6)

```text
Initializing Windows 11 Multi-Monitor OSD
Settings loaded: displayMode=0, skipFullscreenMonitors=0, monitorFilterMode=exclude, filteredMonitors='' (count=0)
APIs resolved: GetThreadDescription=0x..., GetWindowBand=0x..., CreateWindowInBand=0x...
Monitors (left-to-right, top-to-bottom): count=2
  [1] hMon=0x... rect=(0,0)-(2560,1440) 2560x1440 (primary)
  [2] hMon=0x... rect=(2560,0)-(4480,1080) 1920x1080
Found existing Hardware Confirmator window on init: 0x... (or Detected Hardware Confirmator window: 0x...)
Primary OSD shown: rect=(...,...)-(...,...) size=...x...
Cloaked primary OSD window 0x... (in 'Only monitor with...' modes, when primary is fullscreen, or when primary is filtered out)
Created mirror HWND 0x... for monitor 0x... (band=18)
Detected fullscreen window 0x... (class='...') on monitor 0x... (when 'Hide on fullscreen monitors' is enabled)
Primary OSD resized: rect=(...,...)-(...,...) size=...x... (only if dimensions change)
Primary OSD hidden/cloaked (visible=0, cloaked=0)
Uncloaked primary OSD window 0x... (when previously cloaked)
```

## 2. Verification Checklist

### Verified in v0.2
- [x] **Volume keys (Up / Down / Mute):** Native OSD appears simultaneously on primary and all secondary monitors with synchronized fade-in/out and slider updates.
- [x] **Brightness keys (Up / Down) & Mic control:** Native brightness and mic OSDs appear in full on the very first keypress across all monitors.
- [x] **Rounded corners & transparency:** Mirrored OSD pill renders cleanly over desktop wallpapers with no opaque corner box.
- [x] **Display Mode (`allMonitors`):** OSD appears on primary and all secondary monitors simultaneously.
- [x] **Display Mode (`primaryAndCursorMonitor`):** Cursor on secondary → OSD appears on primary + that secondary monitor. Cursor on primary → OSD appears on primary only.
- [x] **Display Mode (`primaryAndActiveWindowMonitor`):** Active window on secondary → OSD appears on primary + that secondary monitor. Active window on primary → OSD appears on primary only.
- [x] **Display Mode (`onlyCursorMonitor`):** Cursor on secondary → OSD appears **only** on that secondary monitor (primary is cloaked). Cursor on primary → OSD appears **only** on primary.
- [x] **Display Mode (`onlyActiveWindowMonitor`):** Active window on secondary → OSD appears **only** on that secondary monitor (primary is cloaked). Active window on primary → OSD appears **only** on primary.
- [x] **Live settings reload:** Switching `Display mode` in Windhawk's **Settings** tab takes effect immediately without restarting `explorer.exe`.

### Verified in v0.3
- [x] **Fullscreen on secondary (unfocused):** Play a fullscreen video (e.g., YouTube/VLC) or borderless game on a secondary monitor while working on the primary monitor, enable **Hide on fullscreen monitors**, and press Volume/Brightness → OSD appears on primary and is hidden on the fullscreen secondary monitor.
- [x] **Fullscreen on primary:** Run a fullscreen video or borderless game on the primary monitor while a secondary monitor shows desktop/apps → primary OSD is cloaked (regardless of **Display mode**) and the secondary mirror still displays cleanly.
- [x] **Normal maximized window (no false positive):** Maximize a normal app (e.g., browser or VS Code) on a secondary monitor (including when the secondary monitor has no taskbar / taskbar is auto-hidden) → OSD is **not** hidden and still renders normally.
- [x] **Window covering fullscreen video:** Place a normal maximized window *over* a fullscreen video on a secondary monitor → OSD is shown again on that monitor.
- [x] **Live toggle:** Toggling **Hide on fullscreen monitors** in Windhawk's **Settings** tab takes effect immediately without restarting `explorer.exe`.

### Verified in v0.4
- [x] **Exclude secondary monitor:** Set **Monitor filter mode** to `Exclude listed monitors` and **Filtered monitor numbers** to a secondary monitor number (per the `Monitors (left-to-right, top-to-bottom)` log) → OSD shows on other monitors and is hidden on the excluded monitor.
- [x] **Exclude primary monitor:** Set **Filtered monitor numbers** to the primary monitor's number → primary OSD is cloaked regardless of **Display mode**, while secondary mirrors still display cleanly.
- [x] **Include mode:** Set **Monitor filter mode** to `Only include listed monitors` with `2` or `1, 3` → OSD appears only on the listed monitor(s).
- [x] **Whitespace & empty list tolerance:** Test formats like `1,2`, `1, 2`, and ` 2 , 3 , ` → parsed identically; verify an empty `Filtered monitor numbers` field disables filtering in both `Exclude` and `Include` modes.
- [x] **Live reload:** Changing **Monitor filter mode** or **Filtered monitor numbers** in Windhawk's **Settings** tab takes effect immediately without restarting `explorer.exe`.

### Verified in v0.5
- [x] **Throttled fullscreen scan & quiet logs:** Enable **Hide on fullscreen monitors**, hold Volume Up/Down continuously for a couple seconds, and verify smooth responsiveness and clean `Mod logs` without per-tick `Synced mirror` / `Skipping mirror` spam.
- [x] **Clean mod disable/re-enable:** Trigger the OSD (including in a mode where primary is cloaked, e.g. `Only monitor with mouse cursor` on a secondary monitor), toggle the mod **OFF** in Windhawk → verify no ghost mirror overlays remain, the primary OSD reappears normally on key press, and `explorer.exe` remains stable. Toggle the mod **ON** again → verify multi-monitor mirroring resumes immediately without restarting `explorer.exe`.

### v1.0-rc6 Verification Items
- [ ] **Clean compile:** Compile in Windhawk (`1.0-rc6`, including `<windhawk_utils.h>`, `InternalGetWindowText`, and `SetThreadDpiAwarenessContext`) with zero compiler errors or warnings.
- [ ] **Renamed mod & Details tab:** Verify `win11-multi-monitor-osd` / **Windows 11 Multi-Monitor OSD** formatting, **Related Mods** section, embedded screenshot, `@license Apache-2.0`, and author links (`@github`, `@twitter`, `@homepage`).
- [ ] **Unload / reload stability:** Trigger the OSD and toggle the mod **OFF** and back **ON** several times; confirm clean unload without crashes (`INFINITE` worker thread join) and normal OSD behavior.

### Remaining Pre-v1.0 Verification Items
- [x] **Position setting sync:** Open `Settings → System → Notifications → Indicators from keyboard actions → Position of on-screen indicators` and switch between **Bottom center**, **Top left**, and **Top center**. Verify secondary monitors immediately match the new position without restarting `explorer.exe`.
- [ ] **Z-order & click-through:** Verify mirror OSDs appear **above** secondary taskbars, Start Menu, and borderless fullscreen windows (e.g., fullscreen YouTube), do not steal keyboard focus, and pass mouse clicks through cleanly.

### Untested / Out of Author Test Scope
- **Mixed DPI:** Proportional sizing and edge margins across monitors with different Windows scale factors (e.g., 150% + 100%).
- **Taskbar work area:** Behavior with Windows' *"Show my taskbar on all displays"* both ON and OFF.
- **Display topology changes:** Disconnecting/reconnecting a monitor, changing display arrangement/primary monitor, or sleep/wake cycles.

## 3. Troubleshooting Common Observations

| Observation | Likely Cause | Diagnostic Check |
| :--- | :--- | :--- |
| Nothing appears on secondary monitors and no `Detected Hardware Confirmator window` log line | Window class or owning thread description differs on that Windows build | Check the log for `Ignoring non-confirmator ... threadDesc='...'` lines to see the exact class name and thread description. |
| Mirror appears **behind** the secondary taskbar | `CreateWindowInBand` failed and fell back to `CreateWindowExW` | Look for `CreateWindowInBand(band=...) failed (err=...)` in the Windhawk log. |
| Dark or opaque rectangular corners behind the rounded OSD pill | `DwmRegisterThumbnail` + `WS_EX_NOREDIRECTIONBITMAP` compositing quirk on that build | Report the Windows build number; we can switch to `WS_EX_LAYERED` or `DwmpCreateSharedThumbnailVisual` + DirectComposition. |
| Mirror stays visible or doesn't log `Primary OSD hidden/cloaked` after OSD fades out | Windows kept the HWND visible/uncloaked and only animated XAML opacity to `0` | Verify in logs whether `Primary OSD hidden/cloaked` fires ~3 seconds after releasing the volume key. |
