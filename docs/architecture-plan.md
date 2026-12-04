# ASCEND — Architecture Plan

## Guiding constraints

- Mobile-first web app wrapped natively for Android; one codebase, two shells.
- Fully offline-capable: the app must work with no network after install.
- Bilingual (ar RTL / en LTR) everywhere, switched at runtime.
- Local-first data: IndexedDB is the source of truth; the network is only ever an enhancement (AI calls, optional cloud backup in Phase 8).
- No secrets in the client. AI features talk to a server endpoint the project controls.
- Additive evolution: new phases add modules, routes and schema stores; nothing existing is rewritten or removed.

## Layers

```
src/main.js            bootstrap + hash router + native/web detection
src/ui/                screens, forms, dom helpers, icons, logo, styles.css
src/locales/           en.js, ar.js (translation tables, code-split)
src/core/
  storage.js           IndexedDB wrapper (idb), schema versioning, migrations
  data.js              repositories: profile, settings, (later) workouts, nutrition
  validate.js          validators shared by forms and import
  units.js             metric/imperial canonicalization and conversion
  i18n.js              locale engine: lookup, direction, date/number formatting
```

Rules: `core` never imports the DOM; `ui` never contains business rules; every module that needs persistence goes through a repository in `data.js`, never touches `storage.js` directly.

## Data model (IndexedDB, versioned, additive migrations only)

- `profile` — single-row user profile from onboarding (Phase 1)
- `settings` — locale, units, theme, notification prefs (Phase 1)
- `exercises` — exercise library, localized names, media references (Phase 2)
- `workouts`, `workout_sets` — sessions and logged sets (Phase 2)
- `plans`, `plan_days` — generated/editable programs (Phase 3)
- `foods`, `meals`, `meal_items` — nutrition database and logs (Phase 4)
- `measurements`, `prs` — body metrics and records for analytics (Phase 5)
- `coach_threads` — local cache of AI coach conversations (Phase 7)
- `sync_meta` — cloud backup cursors (Phase 8)

Schema version bumps only add stores/indexes. Deleting or reshaping a store requires a written migration with a data-preservation test.

## Platform shells

- **Web/PWA:** Vite build, `manifest.webmanifest`, hand-written service worker (`sw.js` generated at build with a precache list) so the whole app works offline. The landing page with the APK download button is the web entry screen.
- **Android:** Capacitor 6 (`com.ascend.app`) wrapping the same `dist/`. Native mode is detected at bootstrap; the landing page and APK button are hidden, and backup export/import uses the Capacitor Filesystem/Share plugins instead of browser download/upload.

## Navigation

Bottom tab bar, additive per phase: Home, Workout (P2), Nutrition (P4), Planner (P3), Progress (P5), AI Coach (P7), Profile. Phase 1 ships Home and Profile plus placeholder tabs that explain they arrive in their phase.

## Phase plan

| Phase | Scope | Key deliverables |
|---|---|---|
| 1 | Core application and user profiles | Shell, router, i18n, theme, onboarding, profile CRUD, home dashboard, export/import backup, offline PWA, Android APK, test suites |
| 2 | Workout tracking and exercise library | Exercise DB with licensed media, session logging, rest timer, history |
| 3 | Smart workout planner | Program generation from profile, splits, weekly schedule, plan editing |
| 4 | Nutrition database and food tracking | Food DB, meal logging, macro targets from profile, nutrition dashboard |
| 5 | Progress analytics | Weight/strength charts, PRs, trend prediction from logged data |
| 6 | AI training analyzer and recommendations | Rule-based program scoring (7 dimensions), exercise alternatives engine; optional server LLM enrichment |
| 7 | AI nutrition and fitness coach | Chat coach via server-side LLM endpoint, age-appropriate guidance |
| 8 | Notifications, cloud backup, sync | Local reminders, optional account-less cloud sync, conflict policy |
| 9 | Polish, performance, release | Perf audit, release signing, store listing assets, final APK |

Each phase: implement, extend the e2e suites, verify the APK, document status honestly, deliver, and only then start the next phase.

## AI boundary

Phases 6–7 introduce server calls. The client knows only an HTTPS endpoint and sends anonymized feature payloads (never keys). Contract and cost notes: `docs/ai-services.md`.

## Testing strategy

- `tests/core.test.js` — unit tests over storage/validate/units/i18n (node:test).
- `tests/e2e.mjs` — puppeteer over the production build at 360x740: full flows in both languages, offline reload, backup round-trip, toasts, validation errors.
- `tests/e2e-small.mjs` — 320x568 viewport, both languages, every screen (small-phone guarantee).
- `tests/e2e-native.mjs` — faked Capacitor runtime: landing hidden, no APK button, no service worker.
- Android APK: structural verification with aapt2/apksigner each phase; device testing whenever a device or emulator is available (none was in Phase 1 — recorded in the phase status).
