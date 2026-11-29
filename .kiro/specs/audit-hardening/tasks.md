# Tasks — Audit Hardening

- [x] H1: schema.js — `validateReferences(gameData)` with full JSON-path errors
- [x] H2: Document `step.action.type` in CONTENT.md; replace silent "Done." with step description fallback
- [x] H3: Expose `performRoomAction` as a public engine API; update renderer to call it
- [x] M4: Scene image `onerror` handler — console warning + fallback SVG
- [x] M5: `room.lockedMessage` support in engine and renderer
- [x] M6: Playground save key namespaced by game title + content fingerprint
- [x] M7: CONTENT.md added at repo root documenting the full content format
- [x] L8: Unknown `meta.theme` values produce a schema validation warning
- [x] L9: `deductions` and `suspects` shape validation added to schema.js
- [x] L10: `meta.startRoom` read by engine; validator confirms it is a valid room id
- [x] L11: Remaining "Done." text leaks fixed with description fallbacks
- [x] L12: Timed-only fields on untimed games produce schema validation warnings
- [x] L13: Mobile 480 px CSS pass in both game.html files
- [x] Tests grown from 139 (72 + 67) to 169 (87 + 82), all green
