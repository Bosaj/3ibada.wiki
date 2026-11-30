# Data sources

3ibada reads times from three tiers, in this order. The Studio footer names the source in use.

| Tier | Covers | Source | Network |
|---|---|---|---|
| 1 | 190 Moroccan cities | `www.habous.gov.ma/data/horaires-YYYY-MM.js` and `hijri.js` | 2 small requests per month, then cached |
| 2 | Anywhere on Earth, and Moroccan months Habous has not published | `api.aladhan.com/v1/calendar` | 1 request per month, then cached |
| 3 | Anything, always available | Built-in astronomical engine | none |

## Habous (official Morocco)

- One monthly file holds every city, so the raw file is stored once and each city is read from it.
- City codes follow the Habous numbering. The old code 303 (Tahla) maps to 94.
- The Hijri date comes from the Habous moon-sighting announcements. When a month has no announced length, day 30 is shown as "29/30" because it depends on the sighting.

## AlAdhan

Used for non-Moroccan places and for months Habous has not published yet. The calculation method and Asr school you choose are sent with the request. Times come back in the place's own local time.

## Offline engine

A NOAA / Meeus solar position model, accurate to about a minute for normal latitudes.

- 14 conventions: Habous (Morocco), MWL, ISNA, Umm Al-Qura, Egyptian, Karachi, Gulf, Kuwait, Qatar, Singapore (MUIS), France (UOIF), Turkey (Diyanet), Moonsighting Committee, Dubai.
- Asr: Standard (shadow ratio 1) or Hanafi (ratio 2).
- High latitudes use the seventh-of-the-night rule when the twilight angle is never reached.
- Qibla uses the great-circle bearing; distance uses the haversine formula.
- Hijri fallback is the arithmetic calendar. It can differ by a day from the official sighting, which is why Habous dates are preferred.

### Time zone rule for Morocco

Morocco's legal time is set by decree and has changed over the years. The offline engine therefore follows **the time zone of your PC** ("Morocco Standard Time" in Windows) instead of a fixed offset. Keep Windows time zone updates on.

For other places the offset is the preset value, or a longitude estimate for places found by online search. The estimate ignores daylight saving. Tier 2 data is not affected, because AlAdhan returns local times.

## Geocoding

**Search worldwide** in Place uses the Open-Meteo geocoding API. The query text is sent to that service. Nothing else about you is.

## Cache and privacy

- Timetables are cached under `%LOCALAPPDATA%\3ibada\cache`. A cached month never triggers a request.
- If a request fails, the app uses the offline engine and retries every 30 minutes.
- No analytics, no account, no telemetry.
