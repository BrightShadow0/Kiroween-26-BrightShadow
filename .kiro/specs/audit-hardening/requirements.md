# Specter Engine — Audit Hardening (Round 4)

## Context
After Round 3, a full engine audit surfaced 13 issues spanning the validation
layer, engine public API, renderer, playground, and CSS. The driver: third-party
developers are building games on the engine via playground.html, and the engine
was not safe enough for content authors who make typos in ids, switch on features
the engine ignores silently, or whose saves collide with built-in games. All 13
issues are fixed and verified live.

---

## Functional Requirements

### FR-1: Referential-integrity validation
`schema.js` must expose `validateReferences(gameData)` that checks every id
cross-reference in a game file and returns a list of errors with full JSON paths.
References checked:
- `room.exits` → valid room ids
- `room.items` → valid item ids
- `room.events` → valid event ids
- Condition `id` / `name` fields → valid item, puzzle, flag, or deduction ids
- Effect `itemId`, `puzzleId`, `endingId`, `deductionId` → valid ids in their
  respective collections
- `item.combinesWith` keys → valid item ids; `result` → valid item id
- `hint.forPuzzle` → valid event id
- `suspect.endingId` → valid ending id
- `suspect.requiresDeductions` entries → valid deduction ids
- `deduction.sources` entries → valid clue ids
- `meta.startRoom` → valid room id
- `meta.onTimerEnd` effects → all effect ids valid

### FR-2: Step action type documented and functional
`step.action.type` must be documented in CONTENT.md as a gated interaction
(the step does not advance until the condition passes). The silent `"Done."`
fallback response when no other text is available must be replaced by a
fallback to the step's own `description` field.

### FR-3: `performRoomAction` as a public engine API
`engine.js` must expose `performRoomAction` as a first-class public method.
The renderer must call it through the public API; it must not reach into engine
internals for room-action dispatch.

### FR-4: Scene image load failure handling
When a `sceneImage` asset fails to load, the engine must log a console warning
and swap in the fallback SVG scene art. The player must never see a broken image.

### FR-5: Locked exit messaging
Rooms must support a `lockedMessage` field. When a player clicks a locked exit,
the engine must journal the custom `lockedMessage` instead of silently doing
nothing.

### FR-6: Playground save-key isolation
`playground.html` must namespace its `localStorage` save key per game title
plus a content fingerprint so playground saves never collide with the built-in
game saves or with each other across different content files.

### FR-7: Content format documentation
A `CONTENT.md` file must exist at the repo root documenting the full content
format for game authors, covering all keys, types, action types, effect types,
condition types, and step mechanics.

### FR-8: Theme enum validation warnings
Unknown `meta.theme` values must produce a schema validation warning so game
authors are alerted to unsupported theme strings.

### FR-9: Deductions and suspects shape validation
`schema.js` must validate the structural shape of `deductions` and `suspects`
arrays (required fields, correct types), not just their presence.

### FR-10: `meta.startRoom` support
The engine must read `meta.startRoom` to set the initial room, and the
validator must confirm the value is a valid room id (covered by FR-1).

### FR-11: `"Done."` text leak fix
All remaining locations where the literal string `"Done."` can surface to the
player as a step or action response must be identified and replaced with
context-appropriate description fallbacks.

### FR-12: Timed-only field warnings
Fields meaningful only for timed games (`timeLimitSeconds`, `onTimerEnd`,
`penaltySeconds`) present in an untimed game's content file must produce
schema validation warnings.

### FR-13: Mobile 480 px CSS pass
Both `forgotten-temple/game.html` and `case-zero/game.html` must include a
`@media (max-width: 480px)` CSS block that keeps the layout usable on small
phones (single-column, legible font sizes, no overflow).

---

## Non-functional Requirements

### NFR-1: Separation invariant preserved
All engine fixes must remain generic. No game-specific identifier may be
introduced into `engine.js`, `renderer.js`, or `schema.js`.

### NFR-2: Tests green
All 169 tests (87 forgotten-temple + 82 case-zero) must pass after the fixes.
Every new validation path and engine behaviour added in this round must have
corresponding happy-path and failure-path test coverage.

### NFR-3: No regressions
Existing game playthroughs for both The Forgotten Temple and Case Zero must
complete successfully end-to-end after all changes.
