# Design system

## Identity: the sky of the day

Prayer is set by the sun, so 3ibada's identity follows it. Three elements carry the brand. Everything else stays quiet.

1. **The sky band.** The top of the Studio, the flyout header, the desktop widget header, the adhan banner and the lock screen card take the colour of the current part of the day. The colour changes at each prayer.
2. **The zellige field.** A star-and-cross pattern (eight-pointed khatam stars whose tips touch, leaving the cross between them) is drawn as fine lines on the band. It sits on one side only, so text always has calm space.
3. **The day arc.** On the Today tab, the sun's path runs from sunrise to Maghrib, with a shallow dip for the night. Each prayer is a tick on the curve, and a saffron dot shows *now*.

This follows what strong Moroccan identities do: a restrained, minimal layout with **one** geometric motif from zellige, bilingual lettering, and earthy colour.

![The sky band at night, with the zellige field and the day arc](https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/screenshots/today-en-dark.png)

## The sky palette

| Part of the day | From → to | Colour |
|---|---|---|
| Night | Isha → Fajr | Indigo `#1B2048` |
| Dawn | Fajr → Chorouq | Plum `#4A3B6B` |
| Morning | Chorouq → Dhuhr | Zellige green `#0E6655` |
| Noon | Dhuhr → Asr | Majorelle blue `#2B35B0` |
| Afternoon | Asr → Maghrib | Ochre `#9A5412` |
| Sunset | Maghrib → Isha | Terracotta `#A63A26` |

Text on the band is warm paper `#F6F1E7`. The single highlight is saffron `#F2B632`: the next prayer's time, the *now* dot, the active tab and the mark.

## Page palette (below the band)

| Role | Light (paper) | Dark (ink) |
|---|---|---|
| Page | `#F2EEE6` | `#0E0F12` |
| Panel, tiles | `#FBF9F4` | `#16181C` |
| Text | `#15130F` | `#EDE8DC` |
| Muted text | `#6F695E` | `#8D8A80` |
| Hairline rule | `#D6CFC0` | `#2A2D33` |
| Action, Majorelle blue | `#2B35B0` | `#8E9BFF` |
| Next marker, saffron | `#D99A00` | `#F2B632` |

## Type

| Use | Face | Why |
|---|---|---|
| All Arabic text, including the wordmark "عبادة" | **Bouazzi Maghribi** (Alef Type Foundry, SIL OFL 1.1), embedded in the exe | A true Maghribi script, the hand of Moroccan manuscripts; drawn about 1.4× larger for body text. Aldhabi is the fallback before Windows 10 1703 |
| Latin wordmark and prayer names | **Sitka Banner**, bold | A warm serif; reads as a printed timetable, not a dashboard |
| Times and countdowns | **Bahnschrift** | DIN-style tabular figures; digits never jitter |
| Interface text | **Segoe UI** | System text |

Bouazzi Maghribi is compiled into the exe and loaded as a private font collection; the others ship with Windows 8.1 and later. If one is missing, DirectWrite substitutes a system font.

## The mark

<img src="https://raw.githubusercontent.com/Bosaj/3ibada/main/docs/logo-plate.svg" width="128" alt="The 3ibada mark">

A *mishkat*: the niche for a lamp in the Verse of Light (24:35). A Moroccan pointed horseshoe arch stands inside its alfiz, the rectangular frame that Moroccan gates and mihrabs put around their arches, and the light hangs in the head of the arch, where a mihrab lamp hangs. The arch stands for prayer and its direction, the light for the hour of the sun that sets each prayer time. It avoids the crescent, dome and minaret that most prayer apps use.

Construction, on a 100-unit square:

| Part | Geometry |
|---|---|
| Alfiz | rectangle from (14, 6) to (86, 94), stroke 4.5 |
| Arch | two circles of radius 24, centres 4 units either side of the axis at y = 40; each arc runs from 25° below its horizontal diameter (the horseshoe return) up to the axis, which gives the slight Almohad point; stroke 7 |
| Jambs | straight down from the springing points to the bottom of the frame |
| Light | disc of radius 9 at (50, 47) |

At 24 px and below the frame is left out and the arch gets heavier, so the icon stays a clear doorway. On icons the mark is saffron (#F2B632) on a night-blue plate (#1B2048).

The geometry lives once in `native/src/logo.rs` and feeds the masthead (Direct2D), the tray and window icons, `res/app.ico`, `docs/logo.svg` and the Store tiles (`packaging/msix/make-assets.ps1` uses the same numbers). To regenerate the files: `3ibada.exe --write-brand <folder>`.

In the masthead the mark is followed by the wordmark **3ibada** · **عبادة**.

## Motion

One small engine (`native/src/anim.rs`): every animated value is a track that retargets from where it is, so nothing jumps when you change your mind midway. Hover 140 ms, toggles and segments 180 to 200 ms, tab entrance and underline 260 to 300 ms, all with a strong ease-out; marks use a small overshoot. Frames run only while a track is moving, and Windows' animation setting turns motion off.

## Layout

- **Today**: the sky band holds the hero (next prayer, time, countdown, progress) on one side and the day arc over the zellige field on the other. Below the band, six tiles show the times; the next one gets a saffron top bar. Under the tiles, two cards show the next Islamic event and either Ramadan (imsak and iftar) or the Qibla.
- **Other tabs**: the band shrinks to the masthead; content sits on paper.
- **Flyout and widget**: the band carries the city, Hijri date and next prayer; the ledger sits below on the panel.
- **Banner**: the whole banner is sky, with a saffron edge.

## Rules

1. Flat fills only: no gradients, no glass, no drop shadows.
2. Saffron is used only for *next* and *now*.
3. Motion only where it means something: nothing animates. The day arc moves with time.
4. Square controls, 36 dip hit targets for steppers and buttons.
5. Arabic mirrors the small surfaces; the Studio keeps its frame with right-to-left text.
