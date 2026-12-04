# ASCEND — Phase 1 Status

Delivered December 4, 2026. Version 0.1.0.

## Shipped

- **App shell:** hash router, bottom tab navigation, Ember dark theme, custom toasts, loading states, no browser alerts.
- **Bilingual UI:** full English (LTR) and Arabic (RTL) at runtime, switch persisted in settings; Arabic uses IBM Plex Sans Arabic, correct numeral and date formatting per locale.
- **Landing page (web):** brand hero, feature overview, APK download button (`dist/ascend.apk`). Suppressed in the native app.
- **Onboarding:** multi-step wizard collecting name, age, height, weight, experience level, goal, training days, equipment, unit preference. Inline bilingual validation per step.
- **Profile:** view/edit from the Profile tab; unit system switch with live conversion; language switch.
- **Home dashboard:** greeting, profile completeness (percent), current stats in the chosen units, phase roadmap placeholders.
- **Data safety:** full export to JSON and import with validation; on native, export/import via Filesystem/Share plugins.
- **Offline:** service worker precaches the entire production bundle; app reloads fully offline.
- **Android APK:** debug-signed `app-debug.apk` (4.36 MB, versionCode 1, versionName 0.1.0, minSdk 22), custom M3 launcher icons in all densities, dark theme, portrait lock.
- **Brand assets:** M3 logo (kettlebell with dumbbell cutout) as single SVG source generating web icons (192/512/maskable), favicon, and all Android mipmaps.

## Verified by automated tests (117 checks, all passing)

- Unit: 10/10 — storage round-trips, validation rules, unit conversions, i18n lookup/fallback.
- E2E at 360x740: 74/74 — full onboarding in both languages, validation errors, profile edit, language and unit switching, offline reload, export/import round-trip, bad-file import rejection, delete-confirmation dialog, APK button present on web landing.
- E2E at 320x568: 28/28 — every screen renders and functions at the smallest target viewport, both languages.
- E2E native mode: 5/5 — landing page hidden, no APK button, no service worker registration under a faked Capacitor runtime.
- APK structural verification: aapt2 (package, version, minSdk, label, assets present including sw.js/manifest/icons) and apksigner (v1+v2 signatures valid). Launcher icons visually inspected at 48–192px: mark stays crisp.

## Not tested — stated honestly

- **The APK was never run on a physical device or emulator.** No Android emulator was available in the build environment (no /dev/kvm). Native behavior was verified only through the faked-runtime e2e suite and structural APK inspection. First real-device launch may surface issues the harness cannot see (splash timing, status bar contrast, filesystem permission prompts on export).
- The debug APK is signed with a local debug keystore. It installs after enabling "install unknown apps" and is not a Play-store build. Updates in later phases must keep the same keystore.

## Known limitations

- Workout, Planner, Nutrition, Progress and AI Coach tabs show phase placeholders by design.
- Backup files are not encrypted; they contain the profile in plain JSON.
- Service worker updates apply on next launch after a new deploy (standard precache behavior).
