# Windows compatibility

3ibada adapts to the Windows it finds. The same exe runs on Windows 10 and 11; the code is written so a Windows 8.1 build is possible.

## Support matrix

| Windows | Status | Notes |
|---|---|---|
| **11** (22H2 and later) | Tested | Rounded corners through DWM, dark title bar, per-monitor DPI v2 |
| **10** (1607 and later) | Expected to work, **not yet tested** | Square corners, same features |
| **8.1** | Possible, **not built or tested** | Needs the Rust Tier-3 `x86_64-win7-windows-msvc` target on nightly. See below |
| 7 and older | Not a goal | |

Tested here: Windows 11 Home build 26300 with a taskbar at the top of the screen.

## Why Windows 8 is not in the normal build

The standard Rust toolchain targets Windows 10 and later. Supporting 8.1 means building with the nightly `x86_64-win7-windows-msvc` target and `-Zbuild-std`. The program itself only calls APIs that exist on 8.1:

- Direct2D 1.0 and DirectWrite (Windows 7 and later)
- WinHTTP, with TLS 1.2 requested explicitly because older Windows does not enable it by default
- `Shell_NotifyIcon` for the tray, `PlaySound` and MCI for audio
- `GetDpiForWindow`, per-monitor DPI and the DWM corner and dark-mode attributes are looked up at run time and skipped when missing

Nobody has produced or run an 8.1 build yet, so treat it as an open task, not a feature. See [Roadmap](Roadmap).

## How it adapts

| Difference | What the program does |
|---|---|
| Rounded window corners (Windows 11 only) | Asks DWM for them; the call is ignored on Windows 10 |
| DPI | Per-monitor v2 from the manifest; falls back to system DPI. Drawing is in device-independent pixels |
| Dark mode | Reads the Windows app-theme setting; re-reads when Windows broadcasts a setting change |
| Taskbar position | Finds `Shell_TrayWnd` and the notification area, works at the top or bottom; re-docks when Explorer restarts (`TaskbarCreated`) |
| Taskbar height and scale | The pill height follows the bar height and DPI |
| Third-party taskbars | Uses the real window rectangles, so top-of-screen bars work (tested) |
| Fonts | Segoe UI for text, Bahnschrift for numerals, Sitka for Latin prayer names, Bouazzi Maghribi for Arabic (embedded; needs Windows 10 1703+ to load, Aldhabi otherwise). All ship with Windows 8.1+; if one is missing, DirectWrite substitutes |

## Known limits

- The Windows 11 **weather / Widgets button** sits left of the tray. The pill finds it through UI Automation (`WidgetsButton`) and docks to its left edge, so the two never overlap. The position is re-checked every 20 seconds because the button changes width with the temperature text. Tested on a top-of-screen taskbar.
- A **vertical taskbar** hides the pill. Use the desktop widget.
- Windows 11 does not officially allow third-party items on the taskbar; the pill is a small always-on-top window placed next to the tray, not an integrated element. Shell updates could change the notification-area geometry.
- Multiple monitors: the pill follows the primary taskbar only.
- The lock screen card is drawn into your own lock-screen image; see [Features](Features#lock-screen-card).
