# Testing & Debugging Guide

Since v0.1.2 has been verified on multi-monitor Windows 11 with Windhawk, use this checklist and debugging workflow when testing new builds or changes.

## 1. Enabling Mod Debug Logs in Windhawk

1. Open **Windhawk** → click **Keyboard Action OSD on All Monitors** → **Advanced** tab.
2. Set **Debug logging** to **Mod logs**.
3. Click **Show log output** (opens the live log viewer).
4. Press **Volume Up / Volume Down** or **Brightness Up / Brightness Down**.

### Expected Healthy Log Output

```text
Initializing Keyboard Action OSD on All Monitors (v0.1.2)
APIs resolved: GetThreadDescription=0x..., GetWindowBand=0x..., CreateWindowInBand=0x...
Found existing Hardware Confirmator window on init: 0x... (or Detected Hardware Confirmator window: 0x...)
Primary OSD shown: rect=(...,...)-(...,...) size=...x...
Created mirror HWND 0x... for monitor 0x... (band=18)
Synced mirror 0x...: srcDpi=...x... dstDpi=...x... thumbSrc=...x... dstRect=(...,...)-(...,...) dstSize=...x...
Primary OSD resized/moved: rect=(...,...)-(...,...) size=...x...
Primary OSD hidden/cloaked (visible=0, cloaked=0)
```

## 2. Verification Checklist

- [x] **Volume keys (Up / Down / Mute):** Native OSD appears simultaneously on primary and all secondary monitors with synchronized fade-in/out and slider updates.
- [x] **Brightness keys (Up / Down) & Mic control:** Native brightness and mic OSDs appear in full on the very first keypress across all monitors.
- [x] **Rounded corners & transparency:** Mirrored OSD pill renders cleanly over desktop wallpapers with no opaque corner box.
- [ ] **Display Mode (`allMonitors`):** OSD appears on primary and all secondary monitors simultaneously.
- [ ] **Display Mode (`cursorMonitor`):** Move mouse cursor to a secondary monitor and press Volume/Brightness → OSD appears on primary + that secondary monitor (and stays hidden on any other secondary monitor). Move cursor back to primary → OSD appears only on primary.
- [ ] **Display Mode (`activeWindowMonitor`):** Focus a window on a secondary monitor and press Volume/Brightness → OSD appears on primary + that secondary monitor even if the mouse cursor is elsewhere. Focus a window on primary → OSD appears only on primary.
- [ ] **Hide on primary monitor (`hideOnPrimaryMonitor`):** Enable `Hide OSD on primary monitor` in Windhawk's **Settings** tab and press Volume/Brightness → OSD does not appear on the primary monitor, while live animated mirrors still appear cleanly on secondary monitor(s). Disable the toggle (or unload the mod) → primary OSD reappears immediately.
- [ ] **Live settings reload:** Switching `Display mode` in Windhawk's **Settings** tab takes effect immediately without restarting `explorer.exe`.
- [ ] **Position setting sync:** Open `Settings → System → Notifications → Indicators from keyboard actions → Position of on-screen indicators` and switch between **Bottom center**, **Top left**, and **Top center**. Verify secondary monitors immediately match the new position without restarting `explorer.exe`.
- [ ] **Mixed DPI:** Test with different scale factors (e.g., 150% primary + 100% secondary) and confirm proportional sizing and edge margins.
- [ ] **Taskbar work area:** Test with Windows' *"Show my taskbar on all displays"* both ON and OFF.
- [ ] **Z-order & click-through:** Verify mirror OSDs appear **above** secondary taskbars, Start Menu, and borderless fullscreen windows (e.g., fullscreen YouTube), do not steal keyboard focus, and pass mouse clicks through cleanly.
- [ ] **Display topology changes:** Disconnect/reconnect a monitor (or change display arrangement / primary monitor) and trigger volume again.
- [ ] **Clean disable/unload:** Disable or recompile the mod in Windhawk and verify no lingering overlay windows remain and `explorer.exe` remains stable.

## 3. Troubleshooting Common Observations

| Observation | Likely Cause | Diagnostic Check |
| :--- | :--- | :--- |
| Nothing appears on secondary monitors and no `Detected Hardware Confirmator window` log line | Window class or title differs on that Windows build | Check the live window class/title of the OSD using Spy++ / WinSpy++ / AutoHotkey Window Spy. |
| Mirror appears **behind** the secondary taskbar | `CreateWindowInBand` failed and fell back to `CreateWindowExW` | Look for `CreateWindowInBand(band=...) failed (err=...)` in the Windhawk log. |
| Dark or opaque rectangular corners behind the rounded OSD pill | `DwmRegisterThumbnail` + `WS_EX_NOREDIRECTIONBITMAP` compositing quirk on that build | Report the Windows build number; we can switch to `WS_EX_LAYERED` or `DwmpCreateSharedThumbnailVisual` + DirectComposition. |
| Mirror stays visible or doesn't log `Primary OSD hidden/cloaked` after OSD fades out | Windows kept the HWND visible/uncloaked and only animated XAML opacity to `0` | Verify in logs whether `Primary OSD hidden/cloaked` fires ~3 seconds after releasing the volume key. |
