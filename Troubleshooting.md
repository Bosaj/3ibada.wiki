# Troubleshooting

## The pill is not on my taskbar

- Check **Settings → Taskbar** is on.
- A **vertical** taskbar hides it (`win::taskbar()` requires `width >= height`). Use the desktop widget instead.
- A **full-screen** app in front hides the pill and desktop widget automatically via `EVENT_SYSTEM_FOREGROUND`.
- After Explorer restarts, the pill re-docks on `TaskbarCreated`. If it does not appear, quit from the tray menu and start `3ibada.exe` again.

## The pill overlaps another icon

- On Windows 11, 3ibada scans the taskbar via UI Automation (`uia::widgets_left`, cached for 20 seconds) to locate `WidgetsButton` as well as `TrayNotifyWnd` and docks to the left of both.
- If a third-party bar or newly toggled system icon shifts width, wait up to 20 s or adjust **Settings → Offset from the tray** (or hold `Shift` and drag the pill horizontally).

## The times are off by an hour

- Moroccan cities with the **Ministry of Habous** source use official published times directly. Check that your PC clock and date are correct.
- When falling back to the **offline astronomical engine** for Morocco, 3ibada reads the PC's Windows time zone (`GetTimeZoneInformation`). Set Windows Time Zone to `(UTC+00:00) Casablanca` and keep Windows updates enabled.
- Worldwide places found via Open-Meteo online search estimate UTC offset from longitude (`(lon / 15).round()`) when offline, which ignores DST; Tier 2 **AlAdhan** returns local times automatically.

## The footer says "Offline astronomical calculation"

Either the network request failed or Habous has not published that month yet (and AlAdhan was unreachable). 3ibada uses the built-in solar model and retries every 30 minutes (`T_RETRY`).

## The Hijri date is a day off

Official Moroccan dates come from Habous crescent sightings (`hijri.js`). When a month's duration is not announced yet, day 30 displays `29/30`. When offline or outside announced months, 3ibada falls back to the Kuwaiti tabular Hijri calendar (`hijri.rs`), which can differ by one day from local sighting.

## No sound at the adhan

- Check **Adhan sound** is not `Silent` and that the prayer's chip under **Alert per prayer** is enabled (Chorouq is off by default).
- Click **Test** in Settings.
- For **Custom file**, ensure the `.wav`/`.mp3`/`.m4a`/`.wma`/`.ogg` file still exists at the saved path (missing files fall back to the built-in Hijaz melody).
- The pre-prayer **Reminder** banner is silent by design; only the prayer entry plays audio.

## The lock screen card does not appear

- Turn on **Settings → Lock screen → Update the card at every prayer** and click **Apply now**.
- Check `%LOCALAPPDATA%\3ibada\lock\last.txt` for the exact status (`OK`, `RESTORED`, or `ERR ...`).
- If Windows Spotlight is active, Windows does not expose a picture stream to back up. Open **Windows Settings → Personalization → Lock screen**, switch **Personalize your lock screen** to **Picture**, pick an image, and click **Apply now** again.
- Lock your PC (`Win + L`) to verify; Windows may take a moment to refresh the image cache.
- Click **Restore original** to restore `%LOCALAPPDATA%\3ibada\lock\original.*`.

## Settings were reset

A malformed `settings.json` falls back to defaults. Delete `%LOCALAPPDATA%\3ibada\settings.json` or repair the JSON while the app is closed.

## Reset everything

1. Right-click the tray icon → **Quit**.
2. Delete `%LOCALAPPDATA%\3ibada`.

## Reporting a problem

Open an issue at <https://github.com/Bosaj/3ibada/issues> with your Windows version and build (`winver`), display scale percentage, taskbar edge, and the contents of `%LOCALAPPDATA%\3ibada\lock\last.txt` if lock-screen related.
