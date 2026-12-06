# Performance and battery

Goal: a prayer-time utility that costs zero noticeable CPU, GPU, or battery while idle in the background.

## Measured (Rust v2)

Windows 11 Home build 26300, release build (`native\target\release\3ibada.exe`), Casablanca, Habous data cached.

| State | Working set | Private memory | CPU |
|---|---|---|---|
| Idle in the tray (pill only) | 13.9 MB | 5.5 MB | 0 ms in 30 s |
| Studio open | about 34 MB | about 19 MB | one 1-second tick on the Today tab |
| Binary | 0.6 MB (`644 KB`) | — | — |

The first version of 3ibada was a self-contained `.NET 10` WPF app (`~78 MB` binary). Rewriting in native Rust over raw Win32 + Direct2D + WinHTTP removes the `.NET` runtime and WPF layout stack.

## What keeps the binary small

| Technique | Effect |
|---|---|
| Rust, static CRT (`+crt-static`), `opt-level = "s"`, LTO, `codegen-units = 1`, `panic = "abort"`, `strip = true` | ~0.6 MB single `.exe`, no VC++ redistributable, no `.NET` |
| Raw Win32 windows + Direct2D / DirectWrite (immediate mode) | no XAML tree, no layout engine, no animation clock |
| WinHTTP (`win.rs`) | uses Windows' built-in TLS stack, no bundled HTTP/TLS crates |
| Hand-written calendar maths (`time.rs`, `hijri.rs`) | zero date-time crate overhead |

## What keeps the CPU at zero

- **One aligned timer (`T_TICK`).** Sleeps until the start of the next wall-clock minute (`(60 - st % 60) * 1000 - ms + 40`). Each tick recomputes the countdown, trims memory if Studio is hidden, repaints visible windows, updates the lock screen if the active prayer changed, and checks alerts.
- **1-second precision only when needed:** armed (`1000 - ms + 5`) only while `Studio` is both visible (`studio_visible`) **and** on the `Today` tab. The pill, flyout, and desktop widget show minutes, so they never wake every second.
- **Event-driven full-screen detection:** uses `SetWinEventHook(EVENT_SYSTEM_FOREGROUND)` instead of polling `GetForegroundWindow`.
- **Zero-activity suspend/lock:** handles `WM_POWERBROADCAST` (`PBT_APMSUSPEND` / resume) and `WM_WTSSESSION_CHANGE` (`WTSRegisterSessionNotification` lock/unlock) to stop the timer completely while locked or sleeping.
- **No animations:** windows repaint only on timer ticks, user input, or shell events.

## What keeps the GPU asleep

All Direct2D render targets (`gfx::Surface` and `lockscreen.rs` WIC target) explicitly request `D2D1_RENDER_TARGET_TYPE_SOFTWARE`, so a laptop with a discrete GPU never wakes it for a once-a-minute clock repaint.

## What keeps memory low

- `release_surface` drops the `ID2D1HwndRenderTarget` whenever a window (`Studio`, `Flyout`, hidden `Pill`/`Widget`/`Banner`) is hidden.
- `win::trim_memory()` (`EmptyWorkingSet`) runs after startup, after `hide_studio()`, and on each idle minute tick when Studio is closed.
- Monthly timetables are cached on disk (`%LOCALAPPDATA%\3ibada\cache`) and held as compact 31-day `[u16; 6]` records.

## Network

Usually 1–2 small requests per month for Habous (`horaires-YYYY-MM.js` + `hijri.js`, plus next-month pre-fetch within 7 days of month-end) or 1 request per month for AlAdhan. Zero background polling.
