# Settings reference

Settings are saved on every change to `%LOCALAPPDATA%\3ibada\settings.json`. You can edit the file while the app is closed.

## Display

| Setting | Values | Default |
|---|---|---|
| Language | English, Français, العربية | English |
| Theme | System, Light, Dark | System |
| 24-hour clock | on, off | on |

## Taskbar

| Setting | Meaning | Default |
|---|---|---|
| Taskbar | Show the pill | on |
| Offset from the tray | Gap in pixels between the pill and the notification area, in steps of 8. Shift + drag the pill does the same | 8 |

## Desktop widget

| Setting | Meaning | Default |
|---|---|---|
| Desktop widget | Show the card | off |
| Lock position | Stop it from being dragged | off |
| Opacity | 40 to 100 % | 96 |

## Notifications

| Setting | Meaning | Default |
|---|---|---|
| Adhan sound | Hijaz melody, chime, custom file, silent | Hijaz melody |
| Test, Choose file | Play now; pick a WAV, MP3, M4A or WMA | |
| Reminder | Minutes before each prayer for a silent banner. 0 turns it off | 15 |
| Alert per prayer | Banner and sound at the prayer time, for each of the six times | Fajr, Dhuhr, Asr, Maghrib, Isha on; Chorouq off |

## Lock screen

| Setting | Meaning | Default |
|---|---|---|
| Update the card at every prayer | Draw the card on your lock-screen picture and refresh it at each prayer | off |
| Place | Right or left, mid-screen | Right |
| Apply now, Restore original | Redraw immediately; put your original picture back (and turn the option off) | |

## Startup

| Setting | Meaning |
|---|---|
| Start with Windows | Adds `3ibada --background` to `HKCU\...\Run` |

## Place

| Setting | Meaning |
|---|---|
| City | One of 190 official Moroccan cities, a world preset, or an online search result |
| Calculation method | Only for non-Moroccan places. Moroccan cities always use the Habous timetable |
| Asr school | Standard (Maliki, Shafi'i, Hanbali) or Hanafi |
| Minute adjustment | Plus or minus 30 minutes per prayer, applied on top of any source |
