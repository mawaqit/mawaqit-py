# Changelog

All notable changes to this library. It follows
[Semantic Versioning](https://semver.org).

## 2.8.1 - 2026-12-25

### Fixed

- `calculate_prayer_times()`: Fajr or Isha could be hours off on a day of the year, at
  latitudes from about 46° up, where the sun barely reaches its angle: Isha was at
  17:14 in Birmingham on 21 July 2027, before Asr, instead of 23:31. adhan-js has the
  same error. The other times are the same, but for a few Fajr and Isha with
  `middle_of_the_night`, which move closer to their angle.
- Near the polar circles, Asr could be hours off around the polar night: it was at
  19:13 in Tromsø on 19 January 2027, after Maghrib, instead of 12:18. Shuruq and
  Maghrib also move by a few minutes on the days the sun barely rises or sets. The
  same minutes as mawaqit-js 1.7.1.

## 2.8.0 - 2026-11-17

### Changed

- The default method of four countries, in `default_calculation_method()` and
  `default_calculation_settings()`: the Muslim World League in the United Kingdom
  and Spain, instead of `north_america`, whose 15° is for North America; and
  `singapore` (20° and 18°, the angles of JAKIM) in Malaysia, instead of `karachi`.
  Over 2027, Fajr is 19 to 37 minutes earlier in London and 15 to 27 in Madrid, Isha
  12 to 24 minutes later in London and 10 to 17 in Madrid, and Fajr 8 to 9 minutes
  earlier in Kuala Lumpur.
- `morocco` has a Fajr angle of 19°, that of the Moroccan Ministry of Habous and
  Islamic Affairs, instead of 18°: Fajr is 4 to 7 minutes earlier in Casablanca.
  The same minutes as mawaqit-js 1.7.0.

## 2.7.0 - 2026-11-14

### Added

- `AccountDisabledError`, a subclass of `AuthenticationError`: the API refuses
  the token of a disabled account, as until its email address is confirmed,
  although logging in returns it.

## 2.6.0 - 2026-11-14

### Added

- `prayer_times.calculate_prayer_times(position, settings, options)`: the prayer
  times of a year at a position, calculated offline, in the shape of
  `client.mosques.prayer_times()`, so `prayer_day()`, `next_prayer()`, `night()`
  and `hijri.today()` read them. The astronomy is ported from adhan-js, with Dhuhr
  a minute after the solar transit: the same minutes as `calculatePrayerTimes()`
  of mawaqit-js 1.5.0, checked on thousands of days.
- `CALCULATION_METHODS`, the angles of 17 methods;
  `default_calculation_settings(country_code)` and
  `default_calculation_method(country_code)`, those of a country, like 15° in
  France; and `calculation_method_name(method, language)`, the name of a method in
  Arabic, English, French, German or Turkish. With the types
  `CalculationPosition`, `CalculationSettings`, `CalculationOptions`,
  `CalculationMethod`, `CalculationMethodAngles` and `CalculatedPrayerTimes`. Like
  `@mawaqit/sdk/prayer-times` 1.5.0 in TypeScript.

## 2.5.0 - 2026-10-19

### Added

- `hijri.event_name(event, language)`: the name of an Islamic event in
  Arabic, English, French, German or Turkish, like `Aïd al-Adha` or
  `Kurban Bayramı`, from a language or a language tag like `fr-FR`. Other
  languages get the English name. Like `eventName(event, language)` in
  TypeScript.

## 2.4.0 - 2026-10-19

### Added

- `hijri.month_name(month, language)`: the name of a Hijri month in Arabic,
  French, German or Turkish, as on the MAWAQIT website, from a language or a
  language tag like `fr-FR`. Other languages get the English name of
  `HijriMonth.label`. Like `monthName(month, language)` in TypeScript.
- `hijri.upcoming_events(settings, timezone)`: the next day of the Islamic new
  year, Ashura, Ramadan, Eid al-Fitr, Arafah and Eid al-Adha at a mosque, with
  its Hijri date and the days until it. Like `upcomingEvents()` in TypeScript.

### Changed

- The docstring of `client.mosques.hijri_settings()` no longer says that
  `prayer_times()` lags behind: the API refreshes their cache together since
  30 September 2026 (mawaqit/api-spec v0.5.3).

### Fixed

- An adjustment outside -2 to 2 counts as 0. The API returns -3 for a French
  mosque that has not chosen its adjustment yet, so its Hijri date was 3 days
  early.

## 2.3.2 - 2026-10-14

### Fixed

- `client.mosques.config()` raised an `APIResponseValidationError` for the mosques whose screens
  have a background color: the API then leaves `backgroundUrl` out, and
  `MosqueConfig.background_url` is now `None`.

## 2.3.1 - 2026-10-08

The first release of these changes: 2.3.0 was tagged by mistake before them, and
not published.

### Added

- `next_prayer(prayer_times, prayer=...)`: the next time of one prayer, like the next
  Maghrib for iftar, or the next Jumu'a. It looks up to a week ahead. Like
  `nextPrayer(prayerTimes, { prayer })` in TypeScript.

## 2.2.0 - 2026-10-08

### Added

- `client.hadiths.random()`: a random hadith in a language, as the mosque
  screens show it, or `None` when none is shorter than `max_length`. It needs no
  API token. Like `client.hadiths.random()` in TypeScript.

### Fixed

- `client.mosques.search()` sends the API token: the API has answered 401
  without one since 6 October 2026, so the search raised an
  `AuthenticationError`.

## 2.1.0 - 2026-10-05

`mawaqit.prayer_times` of 2.1.0b1, with this fix.

### Fixed

- A time entered by mistake earlier than the prayer before it, like 16:30 for Fajr,
  moved the following prayers of the day to the next day. Only an Isha before Maghrib
  is now after midnight, and only within 12 hours of Maghrib.

## 2.1.0b1 - 2026-10-05

### Added

- `mawaqit.prayer_times`: `prayer_day()`, the prayers of a day as datetimes, with
  their iqama, Imsak and Jumu'a; `next_prayer()`; and `night()`, the thirds of the
  night. Like `@mawaqit/sdk/prayer-times` in TypeScript.

## 2.0.0 - 2026-10-05

The first stable release of the new library, with no changes since 2.0.0b5.
The changes since 1.x are those of the betas below.

## 2.0.0b5 - 2026-10-04

### Added

- `client.mosques.get()`: the UUID, name and type of a mosque from its ID. Homes
  are found this way: `client.mosques.search()` does not return them.

## 2.0.0b4 - 2026-10-04

### Added

- `client.mosques.flash_message()`: the flash message of a mosque, or `None`,
  from a much smaller response than `client.mosques.prayer_times()`.

## 2.0.0b3 - 2026-10-04

### Changed

- `HijriMonth.JUMADA_AL_AKHIRA`, `DHU_AL_QADA` and `DHU_AL_HIJJA` are renamed
  `JUMADA_AL_AKHIRAH`, `DHU_AL_QIDAH` and `DHU_AL_HIJJAH`, like in the MAWAQIT
  apps, and their labels follow.

## 2.0.0b2 - 2026-10-04

### Changed

- Build with hatchling 1.32.4 or newer.

## 2.0.0b1 - 2026-10-04

A new library, generated from the OpenAPI description of the API.

### Added

- `MawaqitClient`, a sync client with the same methods as the async one.
- Typed models for every response, with the documentation of each field.
- `mawaqit.hijri`, to compute the Hijri date of a mosque like MAWAQIT does.
- `client.mosques.hijri_settings()` and `client.mosques.config()`.
- Retries with backoff for network errors, timeouts and temporary errors.
- `with_options()`, to change the token, timeout or retries of a client.
- Debug logs of every response, without the token.

### Changed

- Requests are sent with HTTPX instead of aiohttp.
- A client no longer stores a mosque, a position or credentials: they are
  arguments of the methods.
- Methods return models instead of dictionaries.
- A search that finds nothing returns an empty list instead of raising.

### Migrating from 1.x

| 1.x | 2.0 |
| --- | --- |
| `AsyncMawaqitClient(session=session)` | `AsyncMawaqitClient(http_client=httpx_client)` |
| `await client.all_mosques_neighborhood()` | `await client.mosques.search(lat=..., lon=...)` |
| `await client.fetch_mosques_by_keyword(word, page, size)` | `await client.mosques.search(word=word, page=page, items_per_page=size)` |
| `await client.fetch_prayer_times()` | `await client.mosques.prayer_times(uuid)` |
| `data["iqamaCalendar"]` | `prayer_times.iqama_calendar` |
| `MawaqitException` | `MawaqitError` |
| `BadCredentialsException`, `NotAuthenticatedException` | `AuthenticationError` |
| `NotFoundException` | `NotFoundError` |
| `MissingCredentials` | `MawaqitError` |
| `NoMosqueAround`, `NoMosqueFound` | An empty list |

### Removed

- `fetch_mosque_by_id()`.
