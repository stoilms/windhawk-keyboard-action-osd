# Architecture & Windows 11 OSD Internals

## 1. How Windows 11 Renders Keyboard-Action Indicators

Binary and WinRT registration inspection on Windows 11 (verified on Build `26300.9974` / 26H2) shows the following call chain:

1. **Host Process (`explorer.exe`):** `C:\Windows\System32\twinui.dll` (loaded inside `explorer.exe`, not `ShellHost.exe` or `ShellExperienceHost.exe`) handles hardware keyboard triggers and lazily activates the WinRT class `Windows.Internal.HardwareConfirmator.HardwareConfirmatorHost`.
2. **OSD Engine (`Windows.Internal.HardwareConfirmator.dll`):**
   - Spawns a dedicated `HardwareConfirmator UI Thread` with `DispatcherQueueController` + `WindowsXamlManager`.
   - Renders `HWConfirmatorUI.ConfirmatorHostControl` (`ConfirmatorHostControl.xaml`) with ViewModels for Volume, Brightness, Keyboard Brightness, Airplane Mode, Camera Privacy, Quick Mute, and Text indicators.
   - Reads the user's position preference from:
     - `HKCU\Software\Microsoft\Windows\CurrentVersion\SystemSettings\ConfirmatorPosition`
     - `PositionIndex` (`REG_DWORD`): `1` = Bottom center (default), `2` = Top left, `3` = Top center.
3. **Host Window (`twinui.pcshell.dll`):**
   - Instantiates `Windows.Internal.Shell.XamlExplorerHost.XamlExplorerHostWindow`.
   - Creates a single top-level Win32 window of class `XamlExplorerHostIslandWindow` on the dedicated `HardwareConfirmator UI Thread` (uniquely identified via `GetThreadDescription`, since the Win32 window title is empty) in an elevated shell Z-order band (`CreateWindowInBand`), positioned on the primary monitor's work area.

## 2. Why Option A (In-Process DWM Live Thumbnail Mirroring)

Instead of hooking private C++ symbols inside `Windows.Internal.HardwareConfirmator.dll` to clone `HardwareConfirmatorHost` instances (Option B) or redrawing a custom OSD from scratch (Option C), this mod mirrors the live native OSD window onto secondary monitors inside `explorer.exe`:

```mermaid
flowchart LR
    Key["Hardware Key (Vol / Brightness / Mute)"] --> TwinUI["explorer.exe → twinui.dll"]
    TwinUI --> HCH["Windows.Internal.HardwareConfirmator.dll"]
    HCH --> Primary["Primary OSD HWND\n(XamlExplorerHostIslandWindow\n'Hardware Confirmator')"]
    Primary -->|"SetWindowPos / ShowWindow /\nDwmSetWindowAttribute(CLOAK)"| Mod["Mod Worker UI Thread\n(Inside explorer.exe)"]
    Mod -->|"DwmRegisterThumbnail +\nMatched Z-Order Band"| Secondary["Secondary Monitor Mirror HWNDs"]
```

### Design Benefits
- **Zero private PDB symbol dependency:** Hooks only stable public Win32/DWM APIs (`SetWindowPos`, `ShowWindow`, `DwmSetWindowAttribute`, `DestroyWindow`), minimizing breakage across Windows updates.
- **Exact Z-order band parity:** Because the mod executes inside `explorer.exe`, it can call `GetWindowBand(srcHwnd)` and `CreateWindowInBand(..., srcBand)` to place mirror windows in the exact same shell band as the native OSD (above taskbars, Start Menu, and borderless fullscreen apps).
- **Non-blocking shell safety:** Hook callbacks perform an O(1) pointer check once the confirmator HWND is cached and asynchronously `PostMessageW` a coalesced `WM_APP_SYNC` to a dedicated mod UI thread. The worker thread owns all mirror HWNDs and DWM thumbnail handles, guaranteeing zero deadlocks and clean teardown on `Wh_ModUninit()`.

### Known Tradeoffs
- **Mixed-DPI scaling:** Mirror thumbnails are GPU-scaled from the primary monitor's OSD bitmap to each secondary monitor's DPI (`dstDpi / srcDpi`). Scaling down (e.g., 150% → 100%) is sharp; scaling up (e.g., 100% → 200%) may appear slightly softer than native vector XAML.
- **Acrylic backdrop sampling:** Because the mirror displays the composited primary OSD pixels, any subtle background tint from the pill's translucent backdrop reflects the primary monitor's background.
- **Exclusive fullscreen:** Hardware-flipped exclusive DirectX/Vulkan fullscreen apps bypass DWM composition on secondary monitors just as they do for the native OSD on the primary monitor.

## 3. Future Compositing Fallback (`DwmpCreateSharedThumbnailVisual`)

v0.1.0 uses `WS_EX_NOREDIRECTIONBITMAP` + `DwmExtendFrameIntoClientArea({-1, -1, -1, -1})` + `DwmRegisterThumbnail`. If any Windows 11 build exhibits dark/opaque corner artifacts around the rounded OSD pill with `DwmRegisterThumbnail`, the planned upgrade path is binding the live source window via `DwmpCreateSharedThumbnailVisual` (`dwmapi.dll` ordinal `147`) into a DirectComposition `IDCompositionVisual` / `IDCompositionTarget` attached to the `WS_EX_NOREDIRECTIONBITMAP` mirror window.
