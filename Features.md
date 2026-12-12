# Features

## Taskbar pill

![Taskbar pill](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/pill.png)

A small flat capsule docked next to the notification area. It shows the next prayer, its time, the time left, and a thin progress line for the gap between the previous and the next prayer.

- **Click** opens the flyout.
- **Shift + drag** slides the pill along the taskbar. The position is saved.
- **Right-click** opens a menu: Studio, desktop widget, lock position, quit.
- It hides itself while a full-screen app is in front (game, video, presentation).
- It needs a horizontal taskbar. With a vertical taskbar the pill stays hidden and the desktop widget is the alternative.

## Flyout

![Flyout](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/flyout.png)

Opens above (or below) the pill. Shows city, weekday, Hijri date, the next prayer large, and all six times. The next prayer has the saffron marker. Passed prayers are dimmed. It closes when you click elsewhere or press Esc.

## Desktop widget

![Desktop widget](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/widget.png)

A pinnable card with the six times. Off by default.

- Drag it anywhere. Lock the position in Settings or the right-click menu.
- Double-click opens the Studio.
- Opacity from 40 % to 100 %.
- It sits behind normal windows and never takes focus.

## Studio

| Today | Month |
|---|---|
| ![Today](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/today-en-dark.png) | ![Month](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/month-en-light.png) |
| **Qibla** | **Settings** |
| ![Qibla](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/qibla-en-dark.png) | ![Settings](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/settings-en-dark.png) |

| Tab | What it does |
|---|---|
| **Today** | Next prayer, live countdown with seconds, progress to the next prayer, the full list |
| **Month** | Whole month in a table, Friday in blue, today marked, scroll with the wheel, **Export CSV** |
| **Qibla** | Compass with the bearing and the great-circle distance to the Kaaba |
| **Place** | Search 190 Moroccan cities (Arabic, French or English spelling, accents ignored), worldwide presets, online search through Open-Meteo, calculation method, Asr school, minute adjustments |
| **Settings** | Language, theme, 24-hour clock, taskbar, widget, sound, reminders, per-prayer alerts, autostart |

## Lock screen card

![Lock screen card](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/lockscreen.png)

Windows has no widget API for the lock screen, so 3ibada draws a card onto your own lock-screen picture and gives it back to Windows. It is off by default (Settings → Lock screen).

- The card sits **mid-screen at the right** (or left). That area is free on Windows 11: the clock and notifications are at the top and centre, the weather widget is bottom-left, the status icons are bottom-right.
- It shows the city, Hijri date, the next prayer and all six times. It is redrawn only when the prayer changes, about six times a day, so it costs nothing in between.
- Your original image is saved once in `%LOCALAPPDATA%\3ibada\lock\original.*` (or taken from the first version backup). **Restore original** puts it back. The card is never saved as the "original".
- The card has no live countdown, because the lock screen image is a still picture.

## Ramadan, events and Friday

- **Ramadan mode** (on by default, active only in Ramadan): suhoor reminder (45 min before Fajr), imsak (10 min before Fajr), the Maghrib alert becomes **Iftar**, and Today shows imsak and iftar times with the Ramadan day.
- **Islamic calendar**: the Month tab has a Hijri column; New Year, Ashura, Mawlid, Isra and Mi'raj, mid-Sha'ban, first of Ramadan, Laylat al-Qadr, Eid al-Fitr, Arafah, Eid al-Adha and the white days are marked. Today shows the next event and how many days are left. A reminder appears at Maghrib on the eve, when the Islamic day begins.
- **Friday**: Surat al-Kahf at 09:00 and a Jumu'a reminder 45 min before Dhuhr (it replaces the normal Dhuhr reminder that day).
- **Adhkar** (off by default): morning adhkar 20 min after Fajr, evening adhkar 20 min after Asr.

## Keyboard

- **Win+Alt+P** opens or closes the flyout from anywhere (Ctrl+Alt+P if Win+Alt+P is taken).
- In the Studio: **1 to 5** pick a tab, **Ctrl+Tab** / **Ctrl+Shift+Tab** cycle, **← →** change month, **↑ ↓ PgUp PgDn** scroll, **Esc** hides the window.

## Alerts

- At each enabled prayer time a banner appears at the top right and the adhan sound plays. Click the banner to dismiss it and stop the sound.
- A **reminder** shows the banner a set number of minutes before the prayer, silently. Set it to 0 to turn it off.
- Sound choices: a synthesised Hijaz-style melody, a short chime, your own file (WAV, MP3, M4A, WMA), or silent. The built-in sounds are generated in code, so the program carries no audio files.
- After sleep or screen lock the app checks the last few minutes only, so you do not get a burst of old alerts.

## Languages

English, Français, العربية, Español, Deutsch, Nederlands, Türkçe and Bahasa Indonesia. Pick one in **Settings → Display → Language**.

- **Arabic** is set in **Bouazzi Maghribi**, a true Maghribi script (open source, embedded in the app; Aldhabi on Windows older than 10 version 1703), for the interface as well as the wordmark. The pill, flyout, widget and banner mirror right-to-left; the Studio keeps its frame with right-to-left text.
- Turkish and Indonesian use their own prayer names (Sabah, Öğle, İkindi… / Subuh, Zuhur, Asar…).
- Digits stay Latin, as on Moroccan timetables.

| Arabic | Spanish |
|---|---|
| ![Arabic](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/today-ar-light.png) | ![Spanish](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/today-es-light.png) |

## Themes

System, Light or Dark. System follows the Windows app mode and changes live.
