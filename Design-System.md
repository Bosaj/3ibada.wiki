# Design system

## Concept: the departures board

Prayer times are a timetable, so 3ibada looks like one. Think of a station departures board or a printed Habous sheet, not a glowing dashboard.

What that rules out: gradients, glass and blur, drop shadows, pill-shaped everything, emoji icons, decorative illustrations, purple-to-blue accents. What it asks for: flat fills, hairline rules, aligned columns, big numerals, and one clear marker for what matters.

## Rules

1. **Flat.** Solid fills only. Depth comes from one step of tone between page and panel and from 1 px rules.
2. **One marker.** The next prayer gets a 3 px saffron bar. Nothing else uses saffron except the star and the "N" on the compass.
3. **Blue means "you can act or it is live".** Active tab underline, selected controls, the next time, the progress bar.
4. **Numerals are the hero.** Times are set in Bahnschrift, a DIN-style face with tabular figures, so columns line up and digits never jitter while a countdown runs.
5. **Names are quiet.** Segoe UI for words and Arabic, because the display face has no Arabic glyphs.
6. **Square.** Controls have square corners. Window corners are rounded only by Windows 11 itself.
7. **No motion.** Nothing animates. This is a design choice and a battery choice.

## Palette

| Role | Light (paper) | Dark (ink) |
|---|---|---|
| Page | `#F2EEE6` | `#0E0F12` |
| Panel | `#FBF9F4` | `#16181C` |
| Text | `#15130F` | `#EDE8DC` |
| Muted text | `#6F695E` | `#8D8A80` |
| Hairline rule | `#D6CFC0` | `#2A2D33` |
| Accent, Majorelle blue | `#2B35B0` | `#8E9BFF` |
| Next marker, saffron | `#D99A00` | `#F2B632` |
| Input field | `#FFFFFF` | `#1D2025` |

Majorelle blue is the blue of the Marrakech garden walls. Saffron is the second Moroccan colour here. They are used sparingly, so they stay readable.

## Type

| Use | Face | Size |
|---|---|---|
| Next prayer name, Studio | Bahnschrift bold | 64 px |
| Time, Studio | Bahnschrift light | 44 px |
| Countdown | Bahnschrift medium | 30 px |
| Ledger rows | Bahnschrift / Segoe UI | 14 to 26 px |
| Labels | Segoe UI bold, upper case | 11 px |
| Body | Segoe UI | 13 to 14 px |

## The mark

An eight-pointed star (the Rub el Hizb shape), drawn as one 16-point polygon. It is the tray icon, the Studio logo and the pill glyph. The tray icon is rendered in code at start-up, so there is no icon file.

## Layout language

- **Ledger:** name on one side, time on the other, a hairline under every row. Used in the pill flyout, the widget and the Studio.
- **Masthead:** logo, text tabs with a 3 px underline, city and Hijri date on the far side.
- **Settings rows:** label left, one control right. Toggles are rectangular latches, not rounded switches.

## Right-to-left

Arabic mirrors the ledger, header, banner and flyout footer. Text is shaped and ordered by DirectWrite. The Studio keeps its left-to-right frame. A full mirror is on the [Roadmap](Roadmap).

## Accessibility

- Text and background pairs were chosen for strong contrast in both themes. A formal contrast audit has not been done.
- Everything works with the mouse; the flyout closes with Esc.
- Windows scale factors are respected on every monitor.
- A screen-reader pass has not been done yet. The windows are custom drawn, so it needs explicit UI Automation work.
