# barlog

A lifting log for the phone: build a program, see today's session with target
weights worked out for you, and log every set at the rack. Works fully offline.
Written in SwiftUI with SwiftData, for iOS 27.

## Roadmap

Built lean, one working step at a time. CI lands with the skeleton in step 1, so
every feature after it arrives through a check already watched working.

- [ ] **1 — Walking skeleton and CI.** An Xcode project that boots to one screen
      showing the build version, one passing test, and a GitHub Actions workflow
      that builds and tests on every pull request.
- [ ] **2 — PaperKit wired in.** The design system as a package dependency: colour,
      type and spacing tokens in light and dark, and the first screen restyled
      with them.
- [ ] **3 — The maths.** The RPE chart, assumed-max progressions, target weights
      and rounding, as pure Swift with no UI and no storage. Unit tested against
      the numbers in the original spreadsheet.
- [ ] **4 — Storage and seed.** The SwiftData schema (programs, weeks, days, lifts,
      planned sets, sessions, logged sets), versioned from the start, with the
      current five-week block loaded on first launch.
- [ ] **5 — Reading a program.** The app shell and navigation: programs, a
      program's weeks and days, and a day's lifts with their targets. Read-only.
- [ ] **6 — Logging a session.** Today's session: weight, reps and RPE per set, for
      main lifts and accessories alike. Fast number entry, resumable if the app is
      closed mid-session.
- [ ] **7 — Program builder.** Create and edit programs, days, lifts and
      progressions from scratch.
- [ ] **8 — Rest timer.** A timer between sets that survives backgrounding and
      fires a local notification. First real use of Swift concurrency.
- [ ] **9 — History, charts and weekly review.** Past sessions, progress per lift
      with Swift Charts, and the end-of-week review.
- [ ] **10 — HealthKit.** Each finished session saved as a workout.
- [ ] **11 — Backup and sync.** Push the log to an endpoint on the homelab and
      restore from it. First networking: `URLSession`, `Codable`, retries.
- [ ] **12 — Icon, polish and TestFlight.**

Logging (6) comes before the builder (7) on purpose: the seeded block makes the app
usable at the gym as early as possible.

## Layout

```
barlog/            the app target
barlogTests/       unit tests (Swift Testing)
docs/DOMAIN.md     the words this app uses, and what they mean
docs/adr/          decisions, one per file
```

## Working on it

Open `barlog.xcodeproj` in Xcode 27 and run. There is nothing to install and no
configuration. Every change goes through a pull request against `main`.
