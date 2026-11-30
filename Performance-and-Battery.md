# Performance and battery

Goal: a clock that costs nothing you can notice. This is how.

## Measured

Windows 11 build 26300, release build, Casablanca, Habous data cached.

| State | Working set | Private memory | CPU |
|---|---|---|---|
| Idle in the tray (pill only) | 13.9 MB | 5.5 MB | 0 ms in 30 s |
| Studio open | about 34 MB | about 19 MB | one 1-second tick on the Today tab |
| Binary | 0.6 MB | | |

The first version of 3ibada was a self-contained .NET 10 WPF app. The Rust version replaces the runtime and the WPF stack, which is where almost all of that cost was.

## What keeps it small

| Technique | Effect |
|---|---|
| Rust, static C runtime, `opt-level = "s"`, LTO, `panic = "abort"`, stripped | 0.6 MB exe, no VC++ redistributable, no .NET |
| Raw Win32 windows and Direct2D / DirectWrite, no UI framework | no layout engine, no animation clock |
| WinHTTP for network | uses the TLS stack already in Windows, no HTTP crate |
| Calendar maths written by hand | no date-time crate |

## What keeps the CPU at zero

- **One timer.** It fires at the start of each wall-clock minute. Each tick recomputes the countdown, repaints the visible windows, and checks alerts.
- **One-second tick only while it is needed:** the Studio is visible *and* on the Today tab. The pill and flyout show minutes, so they never need it.
- **No polling for full-screen apps.** It listens for the Windows foreground-change event instead.
- **Suspended when idle by the system:** the timer stops on screen lock and on sleep, and recomputes on unlock and resume.
- **No animation.** Windows repaint only when their text changes.

## What keeps the GPU asleep

Drawing uses the Direct2D **software** rasteriser. A laptop with a discrete GPU never wakes it for a once-a-minute repaint.

## What keeps memory low

- A window's render target is released when the window is hidden (Studio closed, flyout dismissed).
- Working-set pages are handed back to Windows after start-up and when the Studio closes.
- Timetables are cached on disk, so a month is parsed once and held as 31 small records.

## Network

About one request per month for the timetable, plus one for the Hijri announcements. No background polling.
