# ASCEND — Phases 2 to 9 Status

Version 1.0.0 (Android versionCode 2). Built December 4, 2026.

## Scope decision

Everything runs on the phone, offline. The owner removed every part of the roadmap that needs a server, an account or a hosted API key:

| Roadmap item | Status |
| --- | --- |
| Cloud backup, cloud sync, accounts, multi-device sync (Phase 8) | Removed on purpose by the owner |
| Server-side AI coach with a hosted model and API key (Phase 7) | Removed on purpose by the owner |
| Server-side AI program analysis / recommendations (Phase 6) | Removed on purpose by the owner |
| Push notifications from a server (Phase 8) | Removed on purpose. Local reminders only |

Where the roadmap had an AI feature, the app has a rule-based version that runs on the phone. It is labeled "Not AI" on screen. It matches keywords and applies fixed rules to the user's own data. Nothing leaves the phone.

## Built

- **Phase 2 Workouts:** 48 built-in exercises (11 muscle groups, Arabic and English names, steps, common mistakes, equipment, level, compound/isolation, alternatives), search and filters, custom exercises. Active workout with sets, reps, kg, add/remove/reorder/skip, previous performance, rest timer, session notes, finish/cancel, draft survives app restarts. History with detail and delete. Personal records (heaviest set, most reps, estimated 1RM labeled as an estimate, total volume). No images or videos are included, text steps only, so no third-party media licenses.
- **Phase 3 Planner:** weekly view, program builder, 3 editable templates (full body, upper/lower, push/pull/legs), activate, pause, duplicate, archive, delete, start a workout from a plan day, schedule notes (overlapping muscles on consecutive days, high frequency or volume, too few rest days). These are rules of thumb, not medical advice.
- **Phase 4 Nutrition:** 68 foods including Egyptian staples (values per serving, estimated ones flagged), search, custom foods, favorites, 4 meals per day, edit quantity, copy yesterday, water counter, calories/protein/carbs/fat/fiber dashboard. Calorie target is a rough formula estimate. Under 18: no calorie target or deficit is ever shown.
- **Phase 5 Progress:** 7 / 30 / 90 day and all-time ranges, workouts per week, weekly volume, sets per muscle, per-exercise heaviest set and estimated 1RM charts (inline SVG, no chart library), consistency, nutrition averages, CSV report export.
- **Phase 6 Analyzer (rule-based):** program structure score 0-100 (balance, recovery spacing, volume vs experience, goal fit), strengths, weak spots, undertrained muscles, alternatives. Suggestions never change anything until the user approves a swap. Progress suggestions (for example "you could try a little more weight") are shown, never applied.
- **Phase 7 Assistant (rule-based, on-device):** keyword answers over the user's own data (last workout, records, plan, protein, water, calories, technique, alternatives). A switch lets the user stop it reading app data. Refuses steroids, extreme diets and medical questions. No calorie advice for under 18. Chat threads can be listed, deleted, or cleared.
- **Phase 8 Reminders and backup:** local notifications (workout days and time, water, daily activity nudge, rest-timer alert) through the Android local notification plugin. JSON export and import now cover all data (schema version 2). Old version 1 backup files still import. There is no cloud backup, so the exported file is the only backup.
- **Phase 9 Polish:** home dashboard with today's plan, food and water, weekly count. Both languages, RTL, 320 px width. The Phase 1 placeholders and the cloud claim are gone.

## Data and updates

- Same IndexedDB database and version. New data lives in new list keys, so no migration is needed and existing profile and settings stay.
- Same package name and the same debug keystore as 0.1.0, versionCode 2, so it installs as an update over the old app. Choose Update, never uninstall (uninstalling deletes the data).
- Export schema version is 2. Importing a file from a newer schema is rejected.

## Tests (all passing at build time)

- Unit 23/23 (exercise and food data integrity, workouts, plans, nutrition math, analyzer, analytics, assistant rules, notification schedule builder, backup round trip with v1 and v2 files).
- E2E 360 px, Phase 1 flows: 74/74.
- E2E 360 px and 320 px, Phases 2-9 flows: 56/56 each (library, workout, planner, analyzer, nutrition, progress, assistant, layout in both languages).
- E2E 320 px layout: 28/28. Native-mode: 5/5.
- APK: aapt2 (package, versionCode 2, permissions), apksigner (valid, same certificate SHA-256 as 0.1.0).

## Not tested

- The APK has never been run on a phone or emulator (no /dev/kvm here). Local notifications, the notification permission prompt, exact timing of scheduled reminders, vibration, and the Android share sheet for export were not tested on a device. Reminders are inexact and Android may delay them with battery saving.
- Browser tests cannot show real Android keyboard behavior with the number inputs.
- Food and exercise data are app-authored approximations. Nutrition values are not lab verified.
- Long-term performance with years of logged history was not measured.

## Known limitations

- No accounts, no sync, no cloud backup. Losing the phone without an exported file loses the data.
- Backup files are not encrypted.
- Template day names are stored in English and shown translated only for the built-in names.
- The assistant is a simple keyword helper. It does not understand free-form questions.
