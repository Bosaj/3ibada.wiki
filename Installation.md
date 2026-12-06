# Installation

3ibada is a single portable native executable (`3ibada.exe`). Nothing is written to the Windows registry unless you enable **Start with Windows**.

## Install

1. Build `native\target\release\3ibada.exe` ([Building from source](Building-from-Source)) or download the release executable.
2. Place `3ibada.exe` in any folder (for example `C:\Tools\3ibada\3ibada.exe`).
3. Run it. On first launch (`settings.json` absent), the Studio opens automatically and the eight-pointed star icon appears in the system tray.
4. Open the **Place** tab and choose your city. All 190 Moroccan cities use the official Ministry of Habous timetable.
5. Optional: turn on **Settings → Startup → Start with Windows**.

## Uninstall

1. Right-click the tray icon (or taskbar pill) and choose **Quit**.
2. If you enabled **Start with Windows**, turn it off first in Settings so the `3ibada` entry under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` is deleted.
3. If you enabled the Lock Screen card, click **Settings → Lock screen → Restore original** first to restore your original wallpaper.
4. Delete `3ibada.exe` and remove `%LOCALAPPDATA%\3ibada`.

## Command-line flags

| Flag | Effect |
|---|---|
| `--background` | Start in the tray and widgets without opening the Studio (ignored on first run when `settings.json` does not exist yet). Autostart uses this flag. |
| `--tab=today\|month\|qibla\|place\|settings` | Open the Studio directly on the specified tab. |
| `--flyout` | Open the taskbar flyout on startup. |

Launching a second instance checks the `Local\3ibada.single` mutex, posts `WM_SHOW_STUDIO` to the running instance's hidden `Ibada.Core` window, and exits immediately.

## Files created by 3ibada

| Path | Content |
|---|---|
| `%LOCALAPPDATA%\3ibada\settings.json` | User settings (`settings.rs`) |
| `%LOCALAPPDATA%\3ibada\cache\` | Cached Habous raw `.js` files and parsed per-city monthly `.json` files |
| `%LOCALAPPDATA%\3ibada\lock\original.jpg` or `original.png` | Untouched backup of your original Windows lock-screen wallpaper |
| `%LOCALAPPDATA%\3ibada\lock\live.png` | Composited lock-screen wallpaper currently applied to Windows |
| `%LOCALAPPDATA%\3ibada\lock\last.txt` | Status string from the most recent lock-screen update (`OK`, `RESTORED`, or `ERR ...`) |
| `%USERPROFILE%\Documents\3ibada-<city>-<yyyy>-<mm>.csv` | Created only when you click **Export CSV** on the **Month** tab |
