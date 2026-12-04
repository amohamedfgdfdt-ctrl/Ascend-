# ASCEND — AI Services

Decision (December 4, 2026, by the owner): no server, no hosted AI, no API keys. The earlier plan for server endpoints was dropped.

What exists instead:

- `src/core/analyzer.js`: rule-based program analysis. Deterministic, runs on the phone, labeled "Not AI".
- `src/core/coach.js`: keyword matching over the user's own on-device data plus fixed reviewed answers, labeled "Not AI". It has a switch to stop it reading app data and refuses unsafe and medical topics.

No data leaves the device and no AI model is used. If hosted AI is ever wanted later, it would be a new decision and a new phase.
