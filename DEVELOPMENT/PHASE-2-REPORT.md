# Phase 2 — Mobile Input and Continuity Fixes

_Source: JARVIS implementation report shared with ALFRED. Revalidate against the pushed commit._

## Changes reported

- Intro copy corrected: BOXROOM is the spacecraft; the lunar mission failed, the crew diverted to Io, and the story begins after the crash.
- Darren's Europa escape pod incident is described separately from BOXROOM.
- Removed a non-canon research-wing line and redirected the objective hint to the west locker.
- Intro layout improved for short landscape screens.
- Added pure joystick input helper at `src/game/input.ts`.
- Joystick uses a centre-based measurement, a 14% dead zone, and rescaled remaining range.
- Added pointer cancel/lost pointer capture handling for stick, fire, jump, use, and reload.
- Added handling for pointer-capture errors.
- Touch look resets on phase changes.
- App automatically pauses when tab/app is backgrounded.
- Removed duplicate collision check and shared the `circleHits` helper in level logic.
- Added `src/game/input.test.ts` and `src/game/level.test.ts`.

## Files reported changed

- `src/game/engine.ts`
- `src/routes/index.tsx`
- `src/styles.css`
- `package.json`
- New input helper and game tests.

## Verification reported

- TypeScript check: passed.
- Relevant ESLint: passed.
- Production build: passed.
- Game tests: 14/14 passed.
- Existing `src/lib` tests: 59/59 passed.
- Full `npm test`: same 8/197 OG/PWA scaffold failures as baseline.
- Game bundle changed from 574,570 to 574,942 bytes.
- Mutation test reportedly caught a deliberately broken slide behavior.

## Not verified

- No physical Android test.
- No verified Android Chrome touch/intro test.
- No confirmed real-device performance measurements.

## Continuity correction

The Europa wreck is Darren's escape pod. BOXROOM crashed on Io. Do not merge these events.
