# Roadmap

Honest status of the Rust rewrite (version 2) compared with the first .NET version.

## Done in version 2

- Rust rewrite: one 0.6 MB exe, no runtime
- Taskbar pill, flyout, desktop widget, adhan banner, tray icon
- Studio: Today, Month (with CSV), Qibla, Place, Settings
- Habous (190 cities), AlAdhan, offline engine, Hijri from moon-sighting
- English, Français, العربية; light and dark; per-monitor DPI
- Lock screen card (placed away from the Windows 11 widget and status icons, original image backed up and restorable)
- Taskbar pill avoids the Windows 11 weather button and follows the taskbar light/dark theme
- Ramadan mode, Islamic events calendar, Friday and adhkar reminders, Win+Alt+P hotkey (v2.1)
- MSIX package and Microsoft Store guide (v2.1)
- iPhone app with Lock Screen widgets (written, not yet compiled)
- Idle CPU 0, idle memory about 14 MB
- New "departures board" design
- Fully right-to-left Studio in Arabic (v2.3)
- Pill on a vertical (left or right) taskbar, stacked above the tray; auto-hide taskbars (v2.4, not yet tried on a real vertical taskbar)
- Choose what the pill and desktop widget show, and the widget size (v2.4)
- Fourteen adhan and Qur'an sounds, and a separate Fajr adhan with "as-salatu khayrun min an-nawm" (v2.4)
- Official Habous times again after the ministry's site began to refuse the app, and Hijri dates that follow each new announcement (v2.4)
- The four schools for Asr, in every city (v2.4)
- Release exe built on GitHub Actions and signed through SignPath once approved (v2.4)

## Not done yet

| Item | Note |
|---|---|
| **Lock screen with Windows Spotlight** | The card needs a picture. If Spotlight is active, Windows hands back no usable image; choose a picture in Windows Settings first |
| **Windows 10 test run** | Expected to work, not yet run |
| **Windows 8.1 build** | Needs the nightly `win7` target; not built or tested |
| **Screen-reader support** | Custom-drawn windows need UI Automation providers |
| **Multi-monitor pill** | Pill follows the primary taskbar only |
| **Official Hijri holidays** | Eid and Ramadan markers in the Month view |
| **Per-prayer sounds** | Fajr can have its own adhan; the other four share one sound |
| **Installer / winget** | Portable exe only; it offers to add its own Start menu and desktop shortcuts (v2.4) |

## Ideas

- Tarawih and Ramadan imsak/iftar view
- Jumuʿa reminder on Friday with a different lead time
- Sunrise-based "forbidden times" markers
