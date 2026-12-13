# Features

## Taskbar pill

![Taskbar pill](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/pill.png)

A see-through strip docked next to the notification area: the taskbar shows behind it, like a native taskbar item, and it lights up when the pointer is over it. It shows the next prayer, its time, the time left, and a thin progress line for the gap between the previous and the next prayer.

- **Click** opens the flyout.
- **Shift + drag** slides the pill along the taskbar. The position is saved.
- **Right-click** opens a menu: Studio, desktop widget, lock position, quit.
- It hides itself while a full-screen app is in front (game, video, presentation) on the taskbar's monitor. Clicking the desktop, Start, search, Task View or Alt+Tab does not hide it, and it goes back above the taskbar after you click the taskbar.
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
| **Practice** | **Practice, Arabic** |
| ![Practice](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/practice-en-dark.png) | ![Practice in Arabic](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/practice-ar-light.png) |
| **Hadith** | **Hadith, Arabic** |
| ![Hadith](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/hadith-en-dark.png) | ![Hadith in Arabic](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/hadith-ar-light.png) |

| Tab | What it does |
|---|---|
| **Today** | Next prayer, live countdown with seconds, progress to the next prayer, the full list. Click a prayer whose time has come to mark it prayed |
| **Practice** | Tasbih counter and prayer log (see below) |
| **Hadith** | Hadith of the day from the Forty Hadith of an-Nawawi (see below) |
| **Month** | Whole month in a table, Friday in blue, today marked, five prayer-log dots per day, scroll with the wheel, **Export CSV** |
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

## Prayer log

Click a prayer tile on **Today** once its time has come, or a dot on **Practice**, to mark it prayed; click again to unmark. Practice shows the last seven days, how many of today's five are marked, and your streak: the number of days in a row with all five marked (an unfinished today does not break it). Month shows five small dots per day once you start using the log.

The log is a small file, `%LOCALAPPDATA%\3ibada\log.json`, kept apart from settings. It never leaves your PC.

## Tasbih

Two modes on **Practice**:

- **33 · 33 · 34**: the after-prayer tasbih. SubhanAllah 33 times, Alhamdulillah 33 times, Allahu Akbar 34 times, 100 in all. The ring fills for each phrase; three dots show which phrase you are on.
- **Free count**: counts without limit, in rounds of 33.

Click the ring or press **Space** (or **Enter**). **Reset** starts again. The count is kept while the app runs.

## Hadith

The **Hadith** tab shows the Forty Hadith of an-Nawawi (42 hadith), one a day in order. The Arabic text stands on the right and a translation on the left: French in French, Turkish in Turkish, English in English, and English (labelled as such) in Spanish, German, Dutch and Indonesian, which have no translation in the collection. The Arabic interface shows the Arabic text alone.

**‹ ›** or the arrow keys step through the collection; **Today** goes back to the hadith of the day. The text is built into the exe (about 95 KB) and works offline. Source: [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api), released into the public domain.

## Motion

The Studio moves only when something changes: a new tab fades in and settles, the saffron underline glides to the new tab, switches slide, hover colours ease in and out, a prayer you mark pops, and the light rises in the logo when the window opens. Durations are 140 to 300 ms with a strong ease-out, and every animation can be interrupted midway.

Frames are drawn at about 60 per second only while something is moving; then the frame timer stops, so idle CPU stays at 0. If **Animation effects** is off in Windows Settings > Accessibility > Visual effects, everything changes instantly.

## Keyboard

- **Win+Alt+P** opens or closes the flyout from anywhere (Ctrl+Alt+P if Win+Alt+P is taken).
- In the Studio: **1 to 7** pick a tab, **Ctrl+Tab** / **Ctrl+Shift+Tab** cycle, **← →** change month or hadith, **↑ ↓ PgUp PgDn** scroll, **Space** counts on Practice, **Esc** hides the window.

## Alerts

- At each enabled prayer time a banner appears at the top right and the adhan sound plays. The **×** closes it, the **speaker** button mutes the sound and keeps the banner, and a click anywhere else dismisses it and stops the sound. While an adhan is still playing the banner stays, so the mute button is always there.
- A **reminder** shows the banner a set number of minutes before the prayer, silently. Set it to 0 to turn it off.
- Sound choices (Settings > Notifications > Adhan sound opens a list with a **Test** button):

| Sound | Source | Size |
|---|---|---|
| Adhan, Hassan II Mosque, Casablanca | Fraguando, CC BY-SA 4.0, Wikimedia Commons | 2.9 MB |
| Adhan, Masjid al-Haram, Mecca | Seyfula Islam, CC BY 3.0, Wikimedia Commons (sound of a video, kept in sounds/) | 2.3 MB |
| Adhan, Prophet's Mosque, Medina | ejaz215, CC BY 3.0, Freesound via Wikimedia Commons | 4.8 MB |
| Adhan, Sabah Fakhri | Public domain, Wikimedia Commons (made louder to match the others, kept in sounds/) | 1.9 MB |
| Adhan, Shalkar, Kazakhstan | Esetok, CC BY-SA 4.0, Wikimedia Commons (sound of a video, kept in sounds/) | 1.7 MB |
| Adhan, Hijaz, late 1800s, wax cylinder | Snouck Hurgronje collection, public domain, Wikimedia Commons | 1.3 MB |
| Adhan, Aaqib Azeez | Atcovi, CC0, Wikimedia Commons | 1.4 MB |
| Adhan, recorded by Andrewler | Andrewler, CC BY-SA 4.0, Wikimedia Commons | 2.1 MB |
| Fajr adhan, Malmö Mosque, Sweden (Fajr only: it says "as-salatu khayrun min an-nawm") | Islamic Center Malmö, CC BY 3.0, Wikimedia Commons (sound of a video, kept in sounds/) | 2.9 MB |
| Adhan, calm voice | Adam-synagda, CC0, Wikimedia Commons | 1.8 MB |
| Qur'an, Al-Fatiha, Mishary Alafasy | mp3quran.net | 0.8 MB |
| Hijaz melody, chime | Generated in code | built in |
| Your own file | WAV, MP3, M4A, WMA | — |
| Silent | | — |

  Recordings are downloaded once, when you choose them, into `%LOCALAPPDATA%\3ibada\sounds`, and then play offline. Until the download finishes (or with no internet) the Hijaz melody plays instead.
- After sleep or screen lock the app checks the last few minutes only, so you do not get a burst of old alerts.

## Languages

English, Français, العربية, Español, Deutsch, Nederlands, Türkçe and Bahasa Indonesia. Pick one in **Settings → Display → Language**.

- **Arabic** is set in **Bouazzi Maghribi**, a true Maghribi script (open source, embedded in the app; Aldhabi on Windows older than 10 version 1703), for the interface as well as the wordmark. The pill, flyout, widget and banner mirror right-to-left; the Studio keeps its frame with right-to-left text.
- Turkish and Indonesian use their own prayer names (Sabah, Öğle, İkindi… / Subuh, Zuhur, Asar…).
- Digits stay Latin, as on Moroccan timetables.

| Arabic | Spanish |
|---|---|
| ![Arabic](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/today-ar-dark.png) | ![Spanish](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/today-es-light.png) |

## Fonts and pictures

**Settings → Fonts and pictures**:

- **Arabic font** and **Latin font**: a list of your installed fonts (for Arabic, only fonts that have Arabic letters), each previewed in its own face. **Default** is Bouazzi Maghribi for Arabic and Sitka Banner for Latin names.
- **Load a font file**: add any .ttf, .otf or .ttc. It is used from where it is; nothing is installed system-wide.
- **Header picture**: none (zellige pattern), **picture of the day** (rotates daily) or one of 11 photos: the Kaaba, the Prophet's Mosque, the Dome of the Rock, Hassan II Mosque, Koutoubia, the Great Mosque of Kairouan, Sultan Ahmed Mosque, Sheikh Zayed Grand Mosque, Badshahi Mosque, the Alhambra and the Great Mosque of Córdoba. The photo sits under a veil of the sky colour, so text stays readable.
- **Use the picture on the lock screen**: the card is drawn on the photo instead of your own picture. Your original is still backed up.

Photos come from Wikimedia Commons under CC BY / CC BY-SA licences. They are downloaded on first use (about 0.3 to 1 MB each) into `%LOCALAPPDATA%\3ibada\pictures` and credited (author and licence) on screen.

## Themes

System, Light or Dark. System follows the Windows app mode and changes live.
