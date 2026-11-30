# Installation

3ibada is a single portable file. Nothing is written to the registry unless you turn on **Start with Windows**.

## Install

1. Build `3ibada.exe` ([Building from source](Building-from-Source)) or take it from a release when one is published.
2. Put it anywhere, for example `C:\Tools\3ibada\3ibada.exe`.
3. Run it. The Studio window opens on first launch. A star icon appears in the notification area.
4. Open **Place** and pick your city. Moroccan cities use the official Habous timetable.
5. Optional: **Settings → Startup → Start with Windows**.

## Uninstall

1. Right-click the tray icon, choose **Quit**.
2. Delete `3ibada.exe`.
3. Delete the data folder `%LOCALAPPDATA%\3ibada` (settings and cached timetables).
4. If you enabled autostart, turn it off first in Settings. That removes the `3ibada` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

## Command-line flags

| Flag | Effect |
|---|---|
| `--background` | Start in the tray, no Studio window. Autostart uses this. |
| `--tab=today\|month\|qibla\|place\|settings` | Open the Studio on a given tab. |
| `--flyout` | Open the taskbar flyout at start. |

Starting a second copy does not run a second process. It asks the first one to show its Studio window.

## Files it creates

| Path | Content |
|---|---|
| `%LOCALAPPDATA%\3ibada\settings.json` | Your settings |
| `%LOCALAPPDATA%\3ibada\cache\` | Monthly timetables so the network is used about once a month |
| `Documents\3ibada-<city>-<yyyy>-<mm>.csv` | Only when you press **Export CSV** |
