# Main features

**Language:** English · [Español](Funcionalidades)

A personal continuous glucose monitor client for Android, with a Wear OS companion and an
optional browser view. It reads a CGM vendor's cloud follower service and turns it into a
display, an alarm clock, a logbook and a set of trend tools — all on your own device.

> ### Not medical advice, and not a medical device
>
> It shows readings it did not measure, through an interface it does not control, and it can be
> late, wrong or silent without warning. **Do not use it to decide a dose or to treat a low.**
> Your manufacturer's app and a fingerstick are the sources that count.

The full list, with the reasoning behind every choice, is in
[FEATURES.md](https://github.com/sebasgm/personal-cgm/blob/main/FEATURES.md).

---

## The current reading

- Large value coloured by its zone, trend arrow, change since the last reading, and a **live age**
  that counts up every second whether or not data arrives.
- **Staleness removes the colour.** A green number forty minutes old reads as "fine" when the
  truth is "unknown".
- The value in the **status bar**, withheld when stale: beside an icon there is no room to say
  "17 minutes ago", so a number would be read as now.
- **The sensor's day count**, red for its final three days — the lead time it takes to have the
  next one to hand.

## The chart

- Full-area trace over an in-range band, a dot per real measurement, and **the line breaks across
  gaps** rather than drawing readings that were never taken.
- Pinch to zoom from fifteen minutes to seven days; drag to browse history, with day arrows, a
  date picker and return-to-now.
- **The tick crossing midnight carries its date**, so three days back never looks like this
  morning.
- **Alarm thresholds as dashed lines** — the levels that will actually wake you.

## Alarms

- **Five independent alarms** — urgent low, low, high, very high, signal loss — each with its own
  threshold, repeat interval and Do Not Disturb setting.
- **Thresholds independent of the display range.** An alarm at the edge of target fires
  constantly, and one that fires constantly gets ignored.
- **Quiet while recovering**, except urgent low: recovering is not a reason to stop reporting a
  severe low.
- **Stale data drives only the signal-loss alarm**, never a low that already ended.
- Alarm state survives restarts, so a restart cannot re-announce what was already heard.

## Trends and patterns

- **GMI and estimated A1C**, plus a chart of both against mean glucose showing why they
  legitimately disagree.
- **Time in range** across five zones, over windows from a day to 90 days.
- **The day drawn twice** from the same percentiles: a ribbon across 24 hours answers *when* a
  rise starts, eight three-hour boxes answer *how much*. Bands rather than averages — 140 with a
  spread of 60–260 and 140 with a spread of 125–155 are different days.
- Tap either chart for a slice's median, middle 50%, 10–90 spread **and the days behind it**.
- **Insulin per day as stacked bars**, basal with bolus on top. A day nobody logged is a gap, not
  a zero: the zero claims no insulin was taken.
- **"The sensor against the strip"**: finger pricks paired with the nearest reading, as mean
  difference and Clarke error grid zones — split by falling, flat and rising, which is what
  separates a sensor reading *high* from one reading *late*.
- **Every statistic states its coverage**, and is shown muted below a reliability threshold.

## Logbook and diary

The **Logbook** is what the sensor measured and cannot be edited; the **Diary** is what a person
did and must be correctable.

- **Insulin**, basal and bolus — and **each dose keeps the glucose you were at when you gave it**,
  copied onto the row, since readings are pruned after a year.
- **Carbohydrates in grams**, with chips for the amounts people actually estimate in. No food
  database, no portion picker.
- Insulin and food **interleaved in one history** — that is how you spot the meal you forgot to
  dose for — and never added together.
- **Finger pricks** drawn as diamonds among the sensor's dots, kept in their own table and never
  joined to the reading series.
- **The meter over Bluetooth**, through the standard Glucose Service: new results arrive on their
  own, with no polling, no scanning and **no location permission**.
- **The strip moves the number on Home**, but only on a flat trace — and **no alarm ever judges
  the blend**: the engine gets the worse of the two real measurements.

## Reports and exports

- **Any window, cut into ranges you choose** — day, week, month or equal parts — with
  distribution, mean, median, time in range and coverage. CSV, JSON, HTML, printable to PDF.
- **A figure every few hours inside each range**: a mean says how the week went, six figures a day
  say *when* in the day it went that way.
- **Coverage, thresholds and the disclaimer travel into the file**, which gets read months later
  by someone who was not there.
- Translated throughout. CSV headers and JSON keys stay English so scripts keep working.

## Projection

- **Optional**, dashed inside a confidence band **measured from the model's own errors** against
  your history rather than assumed.
- **It reports its own hit rate**: it can tell you its 50% band held 48% of the time.
- **Never feeds an alarm, never counts as a reading.** Off by default.

## Accessibility

- **Three typefaces** — system, high-legibility, dyslexia-specific — each labelled by what the
  evidence shows rather than by reputation.
- **Text size, letter spacing and line spacing** as continuous controls, placed above the font
  choice because they help every reader.
- **Three zone palettes**, including colour-blind-safe and high contrast. **Colour is never the
  only cue.**
- Dark mode throughout, since this is an app people open at three in the morning.

## The watch

A Wear OS complication and Data Layer bridge fed from the phone, taking the phone's version
number so the pair cannot drift apart silently.

## Where the readings come from

- **The vendor's follower cloud**, polled about once a minute, **or whatever a companion app on
  the same phone already reads**, over a local broadcast — that route needs no account, no
  password and no network, and supports sensors the app knows nothing about.
- **The app says what it cannot tell you** rather than inventing a status.

## Privacy

- **Everything runs on your device by default.** No account, no analytics, nothing uploaded.
- Credentials encrypted with a key in the hardware keystore; the password only goes to the vendor.
- **History is yours and local**, at minute resolution — which is what makes the long views
  possible.
- An **optional relay** to a server you host: one value in memory, no history, forgotten on
  restart.

---

## What it deliberately does not do

- **Not a medical device.** It describes what happened; it never suggests what to do.
- **Predictions never drive or suppress alarms.**
- **No accounts**, and no caregiver sharing — a device-based alert fails exactly when it is
  needed, on a phone that is dead, offline or asleep.
- **No promise that alarms arrive.** The operating system can delay or suppress notifications,
  and claiming otherwise would be the most dangerous statement in the app.

---

[Releases](https://github.com/sebasgm/personal-cgm/releases) ·
[CHANGELOG](https://github.com/sebasgm/personal-cgm/blob/main/CHANGELOG.md) ·
[FEATURES.md](https://github.com/sebasgm/personal-cgm/blob/main/FEATURES.md) ·
[README](https://github.com/sebasgm/personal-cgm/blob/main/README.md)
