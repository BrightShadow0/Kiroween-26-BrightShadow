# Design — Audit Hardening

## schema.js — validation layer

### validateReferences(gameData)
- New exported function alongside the existing `validate(gameData)`.
- Builds id sets for rooms, items, events, clues, endings, deductions, and
  flags upfront, then walks every reference site in one pass.
- Returns `{ valid, errors }` where each error includes the full JSON path
  (e.g. `rooms[2].exits[0]`, `items[1].combinesWith.sun-disc.result`).
- Coverage: room exits/items/events; condition ids/names; effect itemId /
  puzzleId / endingId / deductionId; combinesWith keys and result values;
  hint.forPuzzle; suspect.endingId and requiresDeductions entries; deduction
  sources; meta.startRoom; meta.onTimerEnd effect ids.

### Shape validation additions
- `deductions` array: each entry requires `id`, `sources` (array of exactly 2
  strings), `text`, and `message`.
- `suspects` array: each entry requires `id`, `name`, `endingId`,
  `notReadyMessage`, `accuseMessage`, and `requiresDeductions` (array).

### Warning-only validations
- Unknown `meta.theme` value → warning, not an error (game still playable).
- Timed-only fields (`timeLimitSeconds`, `onTimerEnd`, `penaltySeconds`) on an
  untimed game → warning per field.
- These warnings ride in a separate `warnings` array on the return value so
  `playground.html` can surface them without blocking play.

## engine.js — public API and fallbacks

### performRoomAction (public)
- Promoted from an internal helper to a named export on the engine instance.
- Signature unchanged; renderer switches from internal access to this method.

### meta.startRoom
- `load()` reads `meta.startRoom` if present and uses it as `currentRoomId`
  instead of `rooms[0].id`.

### Locked exit messaging
- `move` action on a locked room now returns the room's `lockedMessage` (if
  set) in the result message instead of silently returning an error.
- Falls back to a generic "That way is locked." if no `lockedMessage`.

### "Done." elimination
- `trigger` step response priority: step action's `successMessage` →
  step `description` → event `name`. The literal `"Done."` string is removed
  from all fallback chains.

### Scene image load failure
- `renderer.js` attaches an `onerror` handler to every `<img>` created for
  a `sceneImage`. On failure: `console.warn` with the failing key/URL, then
  swap the element for the inline SVG fallback already used when no image is
  provided.

## renderer.js

- Calls `engine.performRoomAction()` via the public method (FR-3).
- Adds `onerror` handler on scene `<img>` elements (FR-4).

## playground.html

- Save key format: `specter_playground_<titleSlug>_<fingerprint>` where
  `fingerprint` is a short hash (djb2 or similar) of the serialised game
  JSON. This ensures a re-uploaded file with different content gets a fresh
  save slot, and that playground saves never share a key with either built-in
  game's `specter_save_<slug>` keys.

## game.html (both apps)

- Add `@media (max-width: 480px)` CSS block: single-column layout, minimum
  44 px tap targets, reduced font size, no horizontal overflow, condensed
  header.

## CONTENT.md (repo root)

- Documents all top-level keys and their types.
- `step.action` section: explains the gated-interaction semantics, that the
  step will not advance until the condition passes, and that `failMessage` is
  shown on failure.
- Lists all supported condition types, action types, and effect types with
  short descriptions.
- Covers `meta.startRoom`, `room.lockedMessage`, `hint.highlightText`, and
  the `meta.theme` enum values.
