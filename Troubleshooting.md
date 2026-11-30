# Troubleshooting

## The pill is not on my taskbar

- Check **Settings → Taskbar** is on.
- A **vertical** taskbar hides it. Use the desktop widget.
- A **full-screen** app in front hides it by design.
- After Explorer restarts the pill re-docks within a second. If it does not, quit and start 3ibada again.

## The pill overlaps another icon

Use **Settings → Offset from the tray**, or hold Shift and drag the pill.

## The times are off by an hour

- Moroccan cities with the Habous source: the times are the official ones. Check that the PC date and time zone are right.
- The offline engine for Morocco follows the **PC time zone**. In Windows, set the time zone to "Casablanca" and keep time zone updates on.
- Other places: pick the city from the list or search online, so the right offset is used. For a place found by online search the offset is estimated from longitude and ignores daylight saving; AlAdhan data, which is what is normally used, is not affected.

## The footer says "Offline astronomical calculation"

The network request failed or the month is not published yet. The app retries every 30 minutes. Times are still accurate to about a minute.

## The Hijri date is a day off

Moroccan dates follow the moon sighting announced by the Ministry. Before an announcement arrives, the date is calculated and shows "29/30" on the uncertain day.

## No sound at the adhan

- Check **Adhan sound** is not Silent and the prayer's alert chip is on.
- Press **Test**.
- A custom file must still exist at the saved path.
- The reminder banner is silent by design.

## The flyout opens again right after I close it

This should not happen. If it does, report it with your Windows version.

## The lock screen card does not appear

- Turn on **Settings → Lock screen** and press **Apply now**. The line under the buttons shows the result.
- With **Windows Spotlight** there is no picture to draw on. Choose Picture in Windows Settings → Personalization → Lock screen, then press Apply now.
- Lock the PC with Win + L to check. Windows can take a moment to load a new image.
- To go back, press **Restore original**.

## Settings were reset

A damaged `settings.json` is ignored and defaults are used. Delete the file or fix the JSON. A UTF-8 byte-order mark at the start of the file is accepted.

## Reset everything

Quit the app and delete `%LOCALAPPDATA%\3ibada`.

## Reporting a problem

Open an issue at <https://github.com/Bosaj/3ibada/issues> with: Windows version and build, scale factor, taskbar position, and what you did.
