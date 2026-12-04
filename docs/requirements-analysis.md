# ASCEND — Requirements Analysis

Source: the user's Arabic master prompt (22 sections), received December 4, 2026. This document condenses it into implementable requirements and records the decisions made with the user before and during Phase 1.

## 1. Product vision

ASCEND is not a weight log. It is a complete fitness platform acting as a smart digital coach, combining eight systems that share one data model:

1. Workout tracking
2. Smart workout planner
3. Nutrition tracking
4. AI fitness coach
5. Training program analysis
6. Exercise recommendations
7. Progress analytics
8. Personal fitness dashboard

The systems must share data so recommendations are grounded in the user's actual training and nutrition history. This drives the central architectural decision: a single local data store with a normalized schema that every module reads and writes, rather than per-feature silos.

## 2. Brand and design

- Premium fitness-technology identity, dark mode first, mobile first, excellent on Android.
- Light professional transitions, clear interactive charts, professional cards, modern typography, consistent icons, micro-interactions, proper loading states, custom toasts. No browser alerts.
- Full bilingual support: Arabic (RTL) and English (LTR), covering every element, switchable at runtime.

Decisions taken with the user (superseding the spec where noted):

- **Palette: Ember.** The spec proposed a purple scheme (#0B0B0F / #8B5CF6). The user asked for new colors and picked Ember from presented options: bg #121110, cards #1C1A18, accent #FF5B2E, sand #E8C27A, text #EFEAE1.
- **No AI-generated look.** Flat surfaces, hairline borders, no glow, no gradients, no generic stock imagery. All icons and the logo are hand-drawn SVG (authored in this project), not generated art.
- **Logo: kettlebell with a dumbbell cut out of the bell** on an orange tile (option M3, user-picked from four batches of hand-drawn candidates). The inner dumbbell is deliberately oversized so the mark stays legible at launcher sizes (verified down to 48px).
- **Type: Barlow Condensed** for display/headings, **IBM Plex Sans** for UI text, **IBM Plex Sans Arabic** for Arabic. All self-hosted via @fontsource (OFL licensed).
- **Landing page.** The web build's main screen is a landing page with an APK download button. On the native Android app the landing page and the download button are suppressed (runtime detection via Capacitor).

## 3. User profile and onboarding (Phase 1 scope)

Collect: name, age, height, current weight, experience level, goal, available training days, equipment access, and unit preference (metric/imperial). Requirements implemented in Phase 1:

- Multi-step onboarding wizard with per-step validation (Arabic and English error messages, inline, no alerts).
- Profile stored locally, editable later from the Profile tab.
- Unit conversion handled centrally (kg/lb, cm/in) so all later modules read one canonical value.
- Profile completeness feeds the home dashboard.

## 4. Systems deferred to later phases (analyzed now, built later)

- **Workout tracking (Phase 2):** exercise library with media, set/rep/weight logging, rest timers, history.
- **Smart planner (Phase 3):** program builder from goal/level/days/equipment, split suggestions, weekly schedule.
- **Nutrition (Phase 4):** food database, meal logging, macro targets computed from profile, daily nutrition dashboard.
- **Progress analytics (Phase 5):** body-weight and strength charts, PRs, prediction (spec section 8: progress prediction from logged trends).
- **AI analyzer and recommendations (Phase 6):** program scoring across seven dimensions (overall score, volume, muscle distribution, exercise order, recovery, weaknesses, improvements), exercise alternatives by equipment/injury/preference. Deterministic rule-based engine locally; LLM optional behind a server.
- **AI coach (Phase 7):** chat-style coach for training and nutrition questions, age-appropriate advice. Server-side LLM, keys never in the frontend (see `docs/ai-services.md`).
- **Notifications, cloud backup, sync (Phase 8):** local reminders, export/import (export/import shipped early in Phase 1 because it is core data safety), optional cloud sync.
- **Polish and release (Phase 9):** performance pass, release signing, store assets.

## 5. Cross-cutting technical requirements (spec section 19)

1. Inspect the environment before choosing tools — done (Node, Chrome, Android SDK available; no emulator).
2. Scalable architecture — layered core/ui split, phase-scoped modules.
3. Clear architecture plan — `docs/architecture-plan.md`.
4. Reliable database — IndexedDB via `idb`, versioned schema that only ever adds stores so updates never lose data.
5. UI separated from logic — `src/core` has no DOM imports; `src/ui` has no business rules.
6. Training, nutrition and analysis separated — separate module namespaces under `src/core` per phase.
7. Clear AI API — `docs/ai-services.md` defines the server contract.
8. No secret keys in the frontend — enforced by design; only a server endpoint URL ships in the app.
9. Input validation — `src/core/validate.js` applied at every form boundary and at import time.
10. Performance and memory — no framework runtime, code-split locales, precached offline bundle.

## 6. Strict development rules (spec section 21) and how Phase 1 honors them

- Complete, testable phases before moving on: Phase 1 ships with 117 automated checks across four suites.
- Never delete existing features when adding a phase: schema migrations only add stores; navigation and routes are additive.
- Keep user data on updates: export/import backup ships in Phase 1; IndexedDB version upgrades are non-destructive.
- Do not claim untested work: `docs/phase-1-status.md` lists exactly what was and was not run.
- Exercise media only from clearly licensed free sources, licenses documented: applies from Phase 2; the convention is established in `LICENSES.md` now.
