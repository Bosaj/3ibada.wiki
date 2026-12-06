# Data sources

3ibada reads prayer times from three tiers in order. The bottom of the Studio Today tab and the flyout footer show which source is active.

| Tier | Covers | Source | Network |
|---|---|---|---|
| 1 | 190 Moroccan cities | `www.habous.gov.ma/data/horaires-YYYY-MM.js` and `hijri.js` | 2 small requests per month, then cached |
| 2 | Worldwide places, and Moroccan months not yet published by Habous | `api.aladhan.com/v1/calendar/{y}/{m}` | 1 request per month, then cached |
| 3 | Any coordinates, always available offline | Built-in NOAA / Meeus engine (`astro.rs`) | none |

## Tier 1: Habous (official Morocco)

- Endpoint pattern: `https://www.habous.gov.ma/data/horaires-{YYYY}-{MM}.js` and `https://www.habous.gov.ma/data/hijri.js`.
- One monthly file contains all 190 Moroccan cities, so the raw file is saved once as `habous_raw_{YYYY}_{MM}.js` alongside `habous_hijri_{YYYY}_{MM}.js`, and each city (`"c": code`) is parsed from it and stored as `ma_habous_{code}_{YYYY}_{MM}.json`.
- Legacy duplicate Habous code `303` (Tahla) automatically maps to `94`.
- Official Hijri dates come from the Ministry's moon-sighting announcements in `hijri.js`. When the current month's length (`duree`) is still `null`, day 30 is marked uncertain and formatted as `29/30 <Month> <Year> AH`.

## Tier 2: AlAdhan

Used for all non-Moroccan locations and for Moroccan months that Habous has not published yet (for example, the next calendar month before Habous uploads it).

- Request URL: `https://api.aladhan.com/v1/calendar/{year}/{month}?latitude={lat}&longitude={lon}&method={api_id}&school={0|1}` (`school=0` Standard, `school=1` Hanafi).
- Cached to `%LOCALAPPDATA%\3ibada\cache\global_{lat}_{lon}_m{api_id}_s{school}_{YYYY}_{MM}.json`.

## Tier 3: Offline astronomical engine

A NOAA / Meeus solar position model (`astro.rs`), typically accurate within about a minute at normal latitudes:

- **14 conventions** (`Method::ALL`): Morocco (Habous `21`), Muslim World League (`3`), ISNA (`2`), Umm Al-Qura (`4`), Egyptian Authority (`5`), Karachi (`1`), Gulf Region (`8`), Kuwait (`9`), Qatar (`10`), Singapore MUIS (`11`), France UOIF (`12`), Turkey Diyanet (`13`), Moonsighting Committee (`15`), Dubai (`16`).
- **Umm Al-Qura Ramadan rule:** adds 30 minutes to Isha during Hijri month 9 (120 min after Maghrib instead of 90 min).
- **Asr school:** Standard shadow factor `1.0` (Maliki, Shafi'i, Hanbali) or Hanafi shadow factor `2.0`.
- **High latitudes:** latitudes at or above `48.5°` (or unreachable solar angles) clamp to the seventh-of-the-night rule (`night * (angle / 60.0)`).
- **Qibla:** great-circle bearing and haversine distance to the Kaaba (`21.422487° N, 39.826206° E`).
- **Hijri fallback:** Kuwaiti tabular arithmetic calendar (`hijri.rs`) when official Habous announcements are unavailable.

### Time zone rule for Morocco

Because Morocco's legal time changes by decree, the offline engine follows **the PC's Windows time zone** (`GetTimeZoneInformation`, including daylight vs. standard bias), falling back to UTC+0 when unavailable. Keep Windows time zone ("Casablanca") and time-zone updates enabled.

For non-Moroccan cities, the offline engine uses the preset city's UTC offset (`utc_min`) or estimates `(lon / 15.0).round() * 60` for Open-Meteo search results (which ignores DST; Tier 2 AlAdhan results are returned in local time and unaffected).

## City catalog & worldwide geocoding

- **190 Moroccan cities** (`cities::CITIES`) + **20 worldwide presets** (`cities::WORLD`: Makkah, Madinah, Al-Quds, Paris, London, Madrid, Brussels, Amsterdam, Berlin, Istanbul, Cairo, Dubai, Doha, Algiers, Tunis, New York, Montreal, Kuala Lumpur, Jakarta, Tokyo).
- Search normalizes Latin accents (`é`, `è`, `ê`, `à`, etc.), Arabic alef/hamza/taa-marbuta/alef-maqsura variants, Arabic diacritics (`U+064B..U+065F`), and punctuation (`-`, `'`, spaces).
- Clicking **Search worldwide** queries `https://geocoding-api.open-meteo.com/v1/search?name=...&count=10&language=en&format=json` and automatically assigns a regional calculation method from the country code (`Method::for_country`).

## Cache and privacy

- Monthly schedules are cached in `%LOCALAPPDATA%\3ibada\cache\`. When within 7 days of the end of a month (or browsing another month in the **Month** tab), missing months are fetched automatically.
- Failed requests fall back silently to the offline engine and retry every 30 minutes (`T_RETRY`).
- No analytics, accounts, or telemetry.
