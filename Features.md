# Main features

**Language:** English · [Español](Funcionalidades)

A personal continuous glucose monitor client for Android, with a Wear OS companion and an
optional browser view. It reads from a CGM vendor's cloud follower service and turns it into a
display, an alarm clock, a logbook and a set of trend tools — all running on your own device.

> ### Not medical advice, and not a medical device
>
> This app shows readings it did not measure, through an interface it does not control. It can
> be late, wrong, or silent without warning, and its alarms can fail to arrive for reasons
> outside its control.
>
> **Do not use it to decide a dose or to treat a low.** Your manufacturer's app and a
> fingerstick are the sources that count. It has not been assessed by any regulator and comes
> with no warranty.

The full list, with the reasoning behind every choice, is in
[FEATURES.md](https://github.com/sebasgm/personal-cgm/blob/main/FEATURES.md). This page is the
highlights.

---

## The current reading

- A large value coloured by its zone, with a trend arrow and the change since the last reading.
- A **live age** that counts up every second, whether or not new data arrives.
- **Staleness removes the colour.** Past a threshold the number turns grey — a green number
  forty minutes old reads as "fine" when the truth is "unknown".
- The value in the **status bar**, drawn into the ongoing notification's icon. A stale value is
  withheld there and replaced with a question mark: beside an icon there is no room to say "17
  minutes ago", so a number would be read as now.
- **The sensor's day count**, red for its final three days and said out loud on the last one —
  three days because what a wearer can do about a sensor running out is have the next one to
  hand, and that has a day or two of lead time in it.

## The chart

- Full-area trace over a pale in-range band, with a dot per real measurement.
- **The line breaks across gaps**, because joining across one draws readings that were never
  taken.
- Pinch to zoom from fifteen minutes to seven days; drag to browse history, with day arrows, a
  date picker and a return-to-now control.
- A clock along the bottom on round wall-clock times. **The tick that crosses midnight carries
  its date** instead of "00:00" — browsing back three days otherwise looks exactly like this
  morning.
- **Alarm thresholds as dashed lines**: the levels that will actually wake you, not the
  display's zone boundaries.

## Alarms

- **Five independently switchable alarms** — urgent low, low, high, very high, signal loss —
  each with its own threshold, repeat interval and Do Not Disturb setting.
- **Thresholds independent of the display range.** An alarm at the edge of target fires
  constantly, and one that fires constantly gets ignored.
- **Quiet while recovering.** A low already coming back up sounds once, stays visible and
  silent, and resumes if the trend stalls. Urgent low opts out: recovering is not a reason to
  stop reporting a severe low.
- **Stale data drives only the signal-loss alarm.** Alarming on a half-hour-old reading wakes
  you for a low that already ended.
- Alarm state survives restarts, so a restart cannot re-announce what was already heard.

## Trends and patterns

- **GMI and estimated A1C**, stated plainly as estimates from sensor data — and *drawn* against
  mean glucose, two straight lines meeting at about 154 mg/dL, so it is visible why they
  legitimately disagree.
- **Time in range** across five zones, over windows from a day to 90 days.
- **The day drawn twice** from the same percentiles: a **ribbon** continuous across 24 hours,
  which answers *when* a rise starts and how long a plateau lasts; and eight **three-hour
  boxes**, which answer *how much*. Bands rather than averages — an hour averaging 140 with a
  spread of 60–260 and one averaging 140 with a spread of 125–155 are different days that a
  chart of averages draws identically.
- Tap either chart for a slice's median, middle 50%, 10–90 spread **and the number of days
  behind it**.
- **Insulin per day as stacked bars**, basal with bolus on top, so a bar's height is the day's
  total and the join in it is the split. A day nobody logged is a gap, not a bar of no height:
  a zero claims no insulin was taken, a gap says only that nothing was written down.
- **"The sensor against the strip"**: finger-prick results paired with the nearest sensor
  reading, reported as the mean difference and the Clarke error grid zones, in words. Split by
  what glucose was doing — falling, flat, rising — because that is what separates a sensor
  reading *high* from a sensor reading *late*.
- **Every statistic states its coverage**, and below a reliability threshold is shown muted
  rather than presented confidently.

## Logbook and diary

Two screens with deliberately different names. The **Logbook** is what the sensor measured and
cannot be edited; the **Diary** is what a person did and must be correctable.

- **Insulin logging** for basal and bolus doses, on a numeric keypad.
- **Each dose keeps the glucose you were at when you gave it**, matched to the reading nearest
  the time the dose was given and copied onto the row — readings are pruned after a year, so
  the pair only survives as a copy. No reading within a quarter of an hour means no glucose at
  all, never a nearest-available figure.
- **Carbohydrates in grams**, with chips for the amounts people actually estimate in. Grams
  only: no food database, no portion picker.
- Insulin and food **interleaved in one history**, since a bolus and the meal it covered only
  make sense beside each other — and that is how you spot the meal you forgot to dose for. They
  are never added together.
- **Finger-prick results**, drawn on the chart as a diamond among the sensor's round dots, kept
  in their own table and never joined to the reading series.
- **Reading the meter over Bluetooth**, through the Bluetooth SIG standard Glucose Service: the
  whole stored history on the first read, then only what is new, with the meter's clock
  measured against the phone's. New results arrive on their own — no polling, no background
  scanning, and **no location permission**, because scanning is the half that needs it.
- **The strip moves the number on Home** for the few minutes it and a sensor reading describe
  the same moment — but only on a flat trace, and **no alarm ever judges the blend**: the
  engine is handed the worse of the two real measurements instead.

## Reports and exports

- **A report over any window, cut into ranges you choose** — by day, week, month, or into equal
  parts — with distribution, mean, median, time in range and coverage for each. Exportable as
  CSV, JSON or HTML, printable to PDF.
- **A figure every few hours inside each range**, at a resolution you pick. A range's mean says
  how a week went; six figures a day say *when* in the day it went that way.
- Mean and median together rather than one standing in for the summary: glucose has far more
  room above target than below it, so the two separate whenever a stretch runs high.
- **Coverage, thresholds and the disclaimer travel into the file.** A file gets mailed, printed
  and read months later by someone who was not there.
- The report is **translated throughout**, including the disclaimer. CSV headers and JSON keys
  stay English on purpose — a script refers to them by name.
- The diary exports too, and each dose carries its glucose in a `glucose_mgdl` column, always
  in mg/dL whatever the phone displays.

## Projection

- An **optional forecast**, dashed inside a confidence band, separated from measured data by a
  visible divider.
- **The band is measured, not assumed** — the spread of the model's actual errors against your
  own history.
- **It reports its own hit rate**, measured on history the band was not fitted to: it can tell
  you its 50% band held 48% of the time.
- Must be acknowledged every time the app opens. **Never feeds an alarm, never counts as a
  reading.** Off by default.

## Accessibility

- **Three typefaces**: the system font, a high-legibility face, and a dyslexia-specific one —
  each labelled with what the evidence actually shows rather than by reputation.
- **Text size, letter spacing and line spacing** as continuous controls, placed *above* the
  font choice because they matter more and help every reader.
- **Three zone palettes**: conventional, colour-blind-safe and high contrast. **Colour is never
  the only cue** — zones also carry position, labels and shape.
- Dark mode throughout, since this is an app people open at three in the morning.

## The watch

- A Wear OS complication and Data Layer bridge, fed from the phone.
- The watch **takes the phone's version number**: they are installed as a pair, and a wrist
  reporting a version of its own drifts from the phone silently.

## Where the readings come from

- **The vendor's own follower cloud**, polled about once a minute, **or whatever a companion app
  on the same phone is already reading**, received over a local broadcast.
- That second route means the app supports sensors it knows nothing about — it inherits every
  sensor the other app reads, and needs **no account, no password and no network**.
- **The app says what it cannot tell you.** It has no way to know whether the broadcast is even
  switched on in the other app, so it names the setting and reports whether anything has
  arrived, rather than inventing a status.

## Privacy

- **Everything runs on your device by default.** No account, no analytics, nothing uploaded.
- Credentials encrypted with a key held in the hardware keystore; the password only ever goes to
  the CGM vendor.
- **History is yours and local** — the app accumulates its own minute-resolution record, which
  is what makes the long-range views possible.
- An **optional relay**, off until configured, pushing the current reading to a server you host.
  The server holds one value in memory, no history, and forgets everything on restart.

---

## What it deliberately does not do

Each is a decision, not an omission.

- **Not a medical device.** It describes what happened; it never suggests what to do.
- **Predictions never drive or suppress alarms.** A model's opinion cannot silence a measured
  low.
- **No accounts.** Sign-in means the vendor's credentials; a lock on the app is a lock on this
  device.
- **No caregiver sharing.** The upstream service already does it, and a device-based alert would
  fail exactly when it is needed — a phone that is dead, offline or asleep.
- **No promise that alarms arrive.** The operating system can delay or suppress notifications,
  and claiming otherwise would be the most dangerous statement in the app.

---

[Releases](https://github.com/sebasgm/personal-cgm/releases) ·
[CHANGELOG](https://github.com/sebasgm/personal-cgm/blob/main/CHANGELOG.md) ·
[FEATURES.md](https://github.com/sebasgm/personal-cgm/blob/main/FEATURES.md) ·
[README](https://github.com/sebasgm/personal-cgm/blob/main/README.md)
