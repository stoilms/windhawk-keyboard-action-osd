# Testing & Debugging Guide

Use this checklist and debugging workflow when testing new builds or changes on multi-monitor Windows 11 with Windhawk.

## 1. Enabling Mod Debug Logs in Windhawk

1. Open **Windhawk** → click **Keyboard Action OSD on All Monitors** → **Advanced** tab.
2. Set **Debug logging** to **Mod logs**.
3. Click **Show log output** (opens the live log viewer).
4. Press **Volume Up / Volume Down** or **Brightness Up / Brightness Down**.

### Expected Healthy Log Output (v0.3-rc2)

```text
Initializing Keyboard Action OSD on All Monitors (v0.3-rc2)
Settings loaded: displayMode=0, skipFullscreenMonitors=0
APIs resolved: GetThreadDescription=0x..., GetWindowBand=0x..., CreateWindowInBand=0x...
Found existing Hardware Confirmator window on init: 0x... (or Detected Hardware Confirmator window: 0x...)
Primary OSD shown: rect=(...,...)-(...,...) size=...x...
Cloaked primary OSD window 0x... (in 'Only monitor with...' modes or when primary is fullscreen and 'Hide on fullscreen monitors' is enabled)
Created mirror HWND 0x... for monitor 0x... (band=18)
Synced mirror 0x...: srcDpi=...x... dstDpi=...x... thumbSrc=...x... dstRect=(...,...)-(...,...) dstSize=...x...
Detected fullscreen window 0x... (class='...') on monitor 0x... (when 'Hide on fullscreen monitors' is enabled)
Skipping mirror on fullscreen monitor 0x... (when 'Hide on fullscreen monitors' is enabled)
Primary OSD resized/moved: rect=(...,...)-(...,...) size=...x...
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

### v0.3-rc2 Verification Items
- [ ] **Fullscreen on secondary (unfocused):** Play a fullscreen video (e.g., YouTube/VLC) or borderless game on a secondary monitor while working on the primary monitor, enable **Hide on fullscreen monitors**, and press Volume/Brightness → OSD appears on primary and is hidden on the fullscreen secondary monitor.
- [ ] **Fullscreen on primary:** Run a fullscreen video or borderless game on the primary monitor while a secondary monitor shows desktop/apps → primary OSD is cloaked (regardless of **Display mode**) and the secondary mirror still displays cleanly.
- [ ] **Normal maximized window (no false positive):** Maximize a normal app (e.g., browser or VS Code) on a secondary monitor (including when the secondary monitor has no taskbar / taskbar is auto-hidden) → OSD is **not** hidden and still renders normally.
- [ ] **Window covering fullscreen video:** Place a normal maximized window *over* a fullscreen video on a secondary monitor → OSD is shown again on that monitor.
- [ ] **Live toggle:** Toggling **Hide on fullscreen monitors** in Windhawk's **Settings** tab takes effect immediately without restarting `explorer.exe`.

### Remaining Pre-v1.0 Verification Items
- [ ] **Position setting sync:** Open `Settings → System → Notifications → Indicators from keyboard actions → Position of on-screen indicators` and switch between **Bottom center**, **Top left**, and **Top center**. Verify secondary monitors immediately match the new position without restarting `explorer.exe`.
- [ ] **Mixed DPI:** Test with different scale factors (e.g., 150% primary + 100% secondary) and confirm proportional sizing and edge margins.
- [ ] **Taskbar work area:** Test with Windows' *"Show my taskbar on all displays"* both ON and OFF.
- [ ] **Z-order & click-through:** Verify mirror OSDs appear **above** secondary taskbars, Start Menu, and borderless fullscreen windows (e.g., fullscreen YouTube), do not steal keyboard focus, and pass mouse clicks through cleanly.
- [ ] **Display topology changes:** Disconnect/reconnect a monitor (or change display arrangement / primary monitor) and trigger volume again.
- [ ] **Clean disable/unload:** Disable or recompile the mod in Windhawk and verify no lingering overlay windows remain, the primary OSD is uncloaked, and `explorer.exe` remains stable.

## 3. Troubleshooting Common Observations

| Observation | Likely Cause | Diagnostic Check |
| :--- | :--- | :--- |
| Nothing appears on secondary monitors and no `Detected Hardware Confirmator window` log line | Window class or owning thread description differs on that Windows build | Check the log for `Ignoring non-confirmator ... threadDesc='...'` lines to see the exact class name and thread description. |
| Mirror appears **behind** the secondary taskbar | `CreateWindowInBand` failed and fell back to `CreateWindowExW` | Look for `CreateWindowInBand(band=...) failed (err=...)` in the Windhawk log. |
| Dark or opaque rectangular corners behind the rounded OSD pill | `DwmRegisterThumbnail` + `WS_EX_NOREDIRECTIONBITMAP` compositing quirk on that build | Report the Windows build number; we can switch to `WS_EX_LAYERED` or `DwmpCreateSharedThumbnailVisual` + DirectComposition. |
| Mirror stays visible or doesn't log `Primary OSD hidden/cloaked` after OSD fades out | Windows kept the HWND visible/uncloaked and only animated XAML opacity to `0` | Verify in logs whether `Primary OSD hidden/cloaked` fires ~3 seconds after releasing the volume key. |
