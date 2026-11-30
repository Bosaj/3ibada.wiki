# Architecture

One crate, one binary, one UI thread. The code is split so that everything about prayer times is plain Rust with unit tests, and everything about Windows is in a few files.

```text
native/
├── build.rs, res/        manifest (DPI, OS list) and version info
├── .cargo/config.toml    static C runtime
└── src/
    ├── time.rs           Date, day arithmetic, "HH:MM" parsing/formatting
    ├── model.rs          Prayer, Method, Day, Location, Settings
    ├── hijri.rs          arithmetic Hijri calendar (fallback)
    ├── astro.rs          offline prayer times (solar position)
    ├── qibla.rs          bearing and distance to the Kaaba
    ├── countdown.rs      next-prayer state machine
    ├── habous.rs         Habous timetable + moon-sighting parser
    ├── aladhan.rs        AlAdhan calendar parser
    ├── cities.rs         190 Habous cities + world presets (generated)
    ├── catalog.rs        accent-insensitive Arabic/French/English search
    ├── schedule.rs       tiered source with disk cache, network injected
    ├── settings.rs       settings.json in %LOCALAPPDATA%
    ├── i18n.rs           EN / FR / AR strings
    │
    ├── win.rs            Win32 helpers: time, DPI, registry, taskbar, HTTP
    ├── gfx.rs            Direct2D / DirectWrite canvas, palette, text styles
    ├── views.rs          pill, flyout, widget, banner drawing
    ├── studio.rs         Studio tabs and controls (immediate mode)
    ├── tray.rs           notification-area icon and menu
    ├── sound.rs          synthesised adhan and file playback
    ├── app.rs            application state
    ├── shell.rs          windows, message loop, timers, actions
    └── main.rs           single-instance guard and start-up
```

The first ten modules have no Windows dependency except `settings.rs` reading one environment variable. They carry 20 unit tests.

## Data flow

```text
 timer (per minute) ──► app::recompute ──► countdown::evaluate ──► Snapshot
                                                  │
 settings/Place ──► schedule::Store ──► cache ──► Habous / AlAdhan / astro
                                                  │
 WM_PAINT ──► views / studio ──► gfx::Canvas ──► Direct2D (software) ──► window
```

## Threads

- **UI thread:** all windows, all state, all drawing.
- **Worker threads:** a short-lived thread per network job (timetable fetch or city search). It sends its result to the UI thread with `PostMessage` and a boxed payload. Workers never touch UI state.

## State and re-entrancy

Application state lives in a thread-local `RefCell`. `app::with(|a| ...)` uses `try_borrow_mut`. If a window message arrives while state is borrowed, the handler skips that step instead of panicking. Code inside `with` never calls a Win32 function that can dispatch messages; it returns the follow-up work as flags and the caller runs it after the borrow ends.

## Drawing

- `gfx::Surface` owns one Direct2D render target per window and recreates it on device loss or DPI change.
- `gfx::Canvas` is a thin set of calls: fill, stroke, line, circle, star, text, clip. Colours are plain `0xRRGGBB`.
- The Studio is **immediate mode**: each paint draws the page and records a list of clickable rectangles. A click looks up the topmost rectangle. There is no widget tree.
- Coordinates are device-independent pixels. The render target carries the DPI.

## Windows

| Window | Style | Behaviour |
|---|---|---|
| Core | hidden | timers, tray messages, power and session events, network results |
| Pill | popup, tool window, topmost, no-activate | docked from `Shell_TrayWnd` and `TrayNotifyWnd` geometry |
| Flyout | popup, topmost | closes when it loses activation |
| Widget | popup, layered, no-activate | `HTCAPTION` hit test gives native dragging |
| Banner | popup, topmost, no-activate | auto-closes after 25 s |
| Studio | overlapped | closing hides it and frees its render target |

## Adding a language

Add the code to `Lang` in `model.rs`, then fill each arm in `i18n.rs` (`t`, `prayer`, `weekday`, `month_name`, `remaining_phrase`). The compiler lists every missing arm.

## Adding a calculation method

Add a variant to `Method` (with its AlAdhan id and label) and one line in `astro::params`.
