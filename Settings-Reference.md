# Settings reference

Settings are saved immediately on every change to `%LOCALAPPDATA%\3ibada\settings.json` (via atomic write-and-rename `.tmp`, and UTF-8 BOM-tolerant on load).

## Display

| Setting | JSON key | Values | Default |
|---|---|---|---|
| Language | `lang` | `En`, `Fr`, `Ar`, `Es`, `De`, `Nl`, `Tr`, `Id` | `En` |
| Theme | `theme` | `System`, `Light`, `Dark` | `System` |
| 24-hour clock | `hour24` | `true`, `false` | `true` |

## Taskbar

| Setting | JSON key | Meaning | Default |
|---|---|---|---|
| Taskbar | `pill_enabled` | Show the taskbar pill | `true` |
| Offset from the tray | `pill_offset` | Gap in DIPs between the pill and the notification area / Widgets button (`0..800`, UI step `8`). `Shift + drag` on the pill adjusts this directly | `8` |

## Desktop widget

| Setting | JSON key | Meaning | Default |
|---|---|---|---|
| Desktop widget | `widget_enabled` | Show the desktop card | `false` |
| Lock position | `widget_locked` | Disable dragging via `HTCAPTION` | `false` |
| Position | `widget_x`, `widget_y` | Saved screen coordinates (`null` = top-right of work area) | `null` |
| Opacity | `widget_opacity` | `40` to `100` % (UI step `5`) | `96` |

## Notifications

| Setting | JSON key | Meaning | Default |
|---|---|---|---|
| Adhan sound | `sound` | `Melodic` (Hijaz), `Chime`, `Custom`, `Silent` | `Melodic` |
| Custom file | `custom_sound` | Path to WAV, MP3, M4A, WMA, or OGG file | `null` |
| Reminder | `reminder_min` | Minutes before each prayer for a silent banner (`0..60`, UI step `5`; `0` disables; Chorouq excluded) | `15` |
| Alert per prayer | `alerts` | 6-element boolean array `[Fajr, Chorouq, Dhuhr, Asr, Maghrib, Isha]` | `[true, false, true, true, true, true]` |

## Reminders

| Setting | Meaning | Default |
|---|---|---|
| Ramadan mode | Suhoor and imsak reminders, iftar alert, Ramadan strip | on |
| Imsak before Fajr | Minutes, 0 to 30 | 10 |
| Suhoor reminder before Fajr | Minutes, 0 to 120 (0 turns it off) | 45 |
| Friday: al-Kahf and Jumu'a | 09:00 and 45 min before Dhuhr | on |
| Morning and evening adhkar | 20 min after Fajr and after Asr | off |
| Remind me on the eve of events | At Maghrib before each event | on |
| Win+Alt+P | Global shortcut for the flyout | on |

## Lock screen

| Setting | JSON key | Meaning | Default |
|---|---|---|---|
| Update the card at every prayer | `lock_enabled` | Re-renders `%LOCALAPPDATA%\3ibada\lock\live.png` when `(date, current_prayer)` changes and sets it via WinRT `LockScreen` | `false` |
| Place | `lock_place` | `Right` or `Left`, mid-screen (`4%` margin) | `Right` |
| Apply now, Restore original | — | Immediate redraw; restore `original.jpg`/`.png` and disable `lock_enabled` | — |

## Startup

| Setting | JSON key | Meaning | Default |
|---|---|---|---|
| Start with Windows | `autostart` | Adds or deletes `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\3ibada` (`"<exe>" --background`) | `false` |

## Place (`location` object)

| Setting | JSON key | Meaning | Default (Casablanca) |
|---|---|---|---|
| Moroccan vs. worldwide | `morocco` | `true` uses Habous Tier 1; `false` uses AlAdhan/offline | `true` |
| Habous city code | `code` | Official city ID (`1..169`, `301..322`) | `58` |
| City & country | `name`, `name_ar`, `country` | Display strings and country label | `"Casablanca"`, `"الدار البيضاء"`, `"Morocco"` |
| Coordinates | `lat`, `lon` | Used by Tier 2 AlAdhan, Tier 3 offline solar model, and Qibla | `33.5731`, `-7.5898` |
| Calculation method | `method` | One of the 14 `Method` enum values (ignored when `morocco: true` if Habous data is present) | `MoroccoHabous` |
| Asr school | `asr_hanafi` | `false` = Standard (1x shadow), `true` = Hanafi (2x shadow) | `false` |
| Minute adjustment | `offsets` | 6-element `i16` array (`-30..+30` min per prayer in UI) applied on top of any source | `[0, 0, 0, 0, 0, 0]` |
