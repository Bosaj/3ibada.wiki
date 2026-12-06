# Architecture

One crate, one binary, one UI thread. The code in `native/` is split so that everything about prayer times is plain Rust with unit tests, and everything about Windows lives in dedicated platform modules.

```text
native/
├── build.rs, res/        app.rc + app.manifest (PerMonitorV2 DPI, OS compatibility)
├── .cargo/config.toml    static C runtime (+crt-static) for x86_64 MSVC
└── src/
    ├── time.rs           Date, Hinnant day arithmetic, "HH:MM" parsing/formatting
    ├── model.rs          Prayer, Method (14), Day, Hijri, Location, Settings, LockPlace
    ├── hijri.rs          Kuwaiti arithmetic Hijri calendar (fallback only)
    ├── astro.rs          offline prayer times (NOAA / Meeus solar position)
    ├── qibla.rs          great-circle bearing and haversine distance to the Kaaba
    ├── countdown.rs      next-prayer state machine and progress ratio
    ├── habous.rs         Habous timetable (horaires-YYYY-MM.js) + moon-sighting parser
    ├── aladhan.rs        AlAdhan monthly calendar JSON parser
    ├── cities.rs         190 Habous cities + 20 world presets (generated)
    ├── catalog.rs        accent-insensitive Arabic/French/English search
    ├── schedule.rs       tiered source with disk cache; network injected
    ├── settings.rs       settings.json persistence in %LOCALAPPDATA%\3ibada
    ├── i18n.rs           EN / FR / AR strings
    │
    ├── win.rs            Win32 helpers: time, DPI, registry, taskbar, WinHTTP, memory trim
    ├── uia.rs            UI Automation taskbar walk for the Windows 11 WidgetsButton (20 s cache)
    ├── gfx.rs            Direct2D / DirectWrite software canvas, palette, text styles
    ├── views.rs          pill, flyout, desktop widget, and banner drawing
    ├── studio.rs         Studio tabs and controls (immediate mode)
    ├── tray.rs           procedural 32x32 star icon, tray tip, popup menu, balloon
    ├── sound.rs          synthesised Hijaz/chime WAV (PlaySoundW) and custom audio (MCI)
    ├── lockscreen.rs     WIC + Direct2D lock-screen compositor + WinRT LockScreen API
    ├── app.rs            application state, Act enum, Ui state, RefCell borrow wrapper
    ├── shell.rs          windows, message loop, minute/second timers, action dispatch
    └── main.rs           single-instance mutex (Local\3ibada.single) and startup entry
```

The first 13 modules have no Win32/WinRT API calls (`settings.rs` reads `LOCALAPPDATA` with a temp-directory fallback) and carry 20 unit tests across 9 modules.

## Data flow

```text
 timer (1 min or 1 s on Today) ──► app::recompute ──► countdown::evaluate ──► Snapshot
                                                              │
 settings / Place ──► schedule::Store ──► cache ──► Habous / AlAdhan / astro
                                                              │
 WM_PAINT ──► views / studio ──► gfx::Canvas ──► Direct2D (software) ──► window
                                                              │
 prayer transition (when enabled) ──► lockscreen::apply ──► WIC + D2D + WinRT LockScreen
```

## Threads

- **UI thread:** owns all windows (`Core`, `Pill`, `Flyout`, `Widget`, `Banner`, `Studio` + child `EDIT`), all state, and all Direct2D drawing.
- **Timetable fetch threads (`WM_FETCHED`):** a short-lived thread runs `schedule::fetch_month` over WinHTTP, writes raw/JSON cache files, and posts the result to `Core`.
- **Online search threads (`WM_ONLINE`):** queries Open-Meteo geocoding over WinHTTP and posts results back to `Core`.
- **Lock-screen worker threads (`lockscreen::spawn` → `WM_LOCKDONE`):** initializes COM (`COINIT_MULTITHREADED`), renders `live.png` via WIC + Direct2D, applies it via WinRT `LockScreen::SetImageFileAsync`, writes `%LOCALAPPDATA%\3ibada\lock\last.txt`, and notifies `Core`.

Workers never touch UI state directly.

## State and re-entrancy

Application state lives in a thread-local `RefCell<Option<App>>`. `app::with(|a| ...)` uses `try_borrow_mut`. If a nested Win32 message arrives while state is borrowed, the handler skips that step instead of panicking. Code inside `with` avoids Win32 calls that dispatch messages; mutations return effect flags (`Fx` in `shell::apply`) which run after the borrow ends.

## Drawing

- `gfx::Surface` owns one `ID2D1HwndRenderTarget` (software rasterizer) per visible window and recreates it on `D2DERR_RECREATE_TARGET` or DPI change.
- `gfx::Canvas` wraps fill, stroke, line, circle, disc, 16-point star polygon (`star8`), axis-aligned clip, and DirectWrite text. Colours are `0xRRGGBB`.
- The Studio is **immediate mode**: every `WM_PAINT` draws the active tab and rebuilds `a.ui.hits` (`Vec<Hit>`). Clicks check the topmost matching rectangle; there is no retained widget tree.
- Coordinates are device-independent pixels (`96.0` base DPI); Win32 message coordinates are scaled by `96.0 / dpi`.

## Windows

| Window | Class | Style | Behaviour |
|---|---|---|---|
| Core | `Ibada.Core` | hidden `WS_OVERLAPPED` | timers, tray callbacks, `WTSRegisterSessionNotification`, `SetWinEventHook(EVENT_SYSTEM_FOREGROUND)`, `TaskbarCreated`, worker messages |
| Pill | `Ibada.Pill` | `WS_POPUP`, `WS_EX_TOOLWINDOW \| WS_EX_TOPMOST \| WS_EX_NOACTIVATE` | docked from `Shell_TrayWnd`, `TrayNotifyWnd`, and UIA `WidgetsButton` |
| Flyout | `Ibada.Flyout` | `WS_POPUP`, `WS_EX_TOOLWINDOW \| WS_EX_TOPMOST` | closes on `WM_ACTIVATE` (`WA_INACTIVE`) or `Esc` |
| Widget | `Ibada.Widget` | `WS_POPUP`, `WS_EX_TOOLWINDOW \| WS_EX_LAYERED \| WS_EX_NOACTIVATE` | `HWND_BOTTOM`, `LWA_ALPHA` opacity, `HTCAPTION` hit-test for drag unless locked |
| Banner | `Ibada.Banner` | `WS_POPUP`, `WS_EX_TOOLWINDOW \| WS_EX_TOPMOST \| WS_EX_NOACTIVATE` | top-right alert, auto-closes after 25 s or on click |
| Studio | `Ibada.Studio` | `WS_OVERLAPPEDWINDOW \| WS_CLIPCHILDREN`, `WS_EX_APPWINDOW` | hosts child Win32 `EDIT` on Place tab; closing hides window, frees surface, and trims working set |

## Legacy .NET version (`src/` and `tests/`)

The repository root also preserves the initial `.NET 10` (`WPF` + `WinRT`) version across `Ibada.Core`, `Ibada.App` (with `WPF-UI` and `Deskband11Lib.Wpf`), and `Ibada.Tests` (25 xUnit tests). Active development targets `native/`.

## Extending

- **Add a language:** add a variant to `Lang` in `native/src/model.rs`, then complete the match arms in `native/src/i18n.rs` (`t`, `prayer`, `weekday`, `month_name`, `remaining_phrase`) and `Hijri::month_name` / `Hijri::format` in `model.rs`.
- **Add a calculation method:** add a variant to `Method` in `native/src/model.rs` (with its AlAdhan `api_id` and `label`) and its parameters in `astro::params` in `native/src/astro.rs`.
