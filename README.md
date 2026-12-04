# ASCEND

Reach Your Next Level.

Fitness, workout and nutrition tracker that works fully on the phone, offline. Packaged as a mobile-first web app (PWA) and a native Android APK (Capacitor wrapper). Cloud sync, accounts and server AI were left out on purpose. The analyzer and assistant are rule-based and labeled as such.

## Status

Version 1.0.0: phases 1 to 9 built in their local-only form. See `docs/phases-2-9-status.md` for what was built, what was removed, what is tested and what is not. Phase 1 notes: `docs/phase-1-status.md`.

## Stack

- Vanilla JS (ES modules), no UI framework
- Vite 5 build, custom service worker for full offline support
- IndexedDB (via `idb`) for all local data
- Capacitor 6 for the Android app (`com.ascend.app`)
- Fonts: Barlow Condensed, IBM Plex Sans, IBM Plex Sans Arabic (self-hosted via @fontsource)
- Languages: English (LTR) and Arabic (RTL), full UI switch at runtime

## Layout

```
src/core/       data layer: storage (IndexedDB), units, validation, seed data, i18n engine
src/locales/    en.js, ar.js translation tables
src/ui/         dom helpers, icons, logo, forms, screens, styles
src/main.js     router/bootstrap; detects native vs web (native hides the landing page)
scripts/        icon and Android asset generators (logo source: src/ui/logo.js)
tests/          node:test unit suite + puppeteer e2e suites (desktop, small-screen, native)
android/        Capacitor Android project
docs/           requirements analysis, architecture plan, phase status, AI services notes
```

## Commands

```bash
npm install
npm run dev        # local dev server
npm run build      # production build into dist/
npm test           # unit tests (10)
npm run e2e        # build + full e2e suite (74 checks, writes screenshots to tests/screens/)
node tests/e2e-small.mjs   # small-viewport suite, 320x568 (28 checks)
node tests/e2e-native.mjs  # native-mode suite, faked Capacitor runtime (5 checks)
```

## Android build

Requires JDK 17 and Android SDK (platform 34, build-tools 34.0.0).

```bash
npm run build
npx cap sync android
cd android && ./gradlew assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```

The debug APK is signed with the local debug keystore. Keep that keystore: updates must be signed with the same key or Android refuses to install over the existing app. Release signing is part of Phase 9.

## Brand

Ember palette (user-approved, replaces the spec's purple): background #121110, cards #1C1A18, accent #FF5B2E, sand #E8C27A, text #EFEAE1. Logo: kettlebell with a dumbbell cut out of the bell, drawn in `src/ui/logo.js` as the single source for all generated icons. Flat design, hairline borders, no glow, no gradients.

## License notes

See `LICENSES.md`.
