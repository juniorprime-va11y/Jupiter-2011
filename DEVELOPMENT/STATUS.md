# Development Status

_Last consolidated: 2026-12-02. Based on project reports and patch review shared with ALFRED; confirm against the current local checkout before further implementation._

## Current phase

**Mobile mini-prototype — incremental improvement.**

The game source is not yet stored in this repository. The original playable project exists in the developer's working project and must be pushed here by JARVIS or from the development machine. Documentation is centralized here first.

## Known application architecture

A prior JARVIS audit found the project is a **TanStack Start + Nitro + React** application. The game route dynamically imports the game engine. The game uses Three.js and TypeScript. Do not assume it is a bare Vite app.

Reported key game files:
- `src/game/engine.ts`
- `src/game/level.ts`
- `src/game/audio.ts`
- `src/game/types.ts`
- `src/routes/index.tsx`
- `src/styles.css`

A multiplayer scaffold existed at `src/lib/multiplayer/p2p.ts`, but it was unused. It was left untouched.

## Phase 1 audit — baseline findings

Reported by JARVIS:
- Level is a 17 × 22 grid, built into 5 merged meshes and 180 collision boxes.
- TypeScript check passed.
- ESLint on game/routes passed.
- Production build passed.
- Game chunk: approximately 574 KB raw / 144 KB gzip.
- React/router chunk: approximately 432 KB raw / 134 KB gzip.
- 189/197 tests passed; 8 failures were in existing OG/PWA scaffold tests.
- Level reachability checks passed for spawn, supply cache, lab, shelter, and creature start.
- No browser/device runtime test was completed because Chromium could not be downloaded.
- Enemy baseline: 100 HP; 34 damage per shot (three hits to kill); enemy speed 3.35 m/s vs player 4.55 m/s; instant 20-damage attack at 1.55 m without telegraph; hit cylinder larger than visible body; straight-line chase with limited sidestep; could get stuck on an ice-field wall; aggro could occur through walls.
- Touch joystick originally lacked a dead zone and had a mismatch between touch origin and ring centre.
- Scene used 7 point lights plus directional/hemisphere/ambient lighting and two scene renders per frame.
- Procedural Web Audio existed; distant creature ambience, radio, and surface-specific footsteps were absent.

## Phase 2 — completed according to JARVIS report

Reported changes:
- Corrected intro copy to identify BOXROOM as the spacecraft and describe the Moon mission, navigation failure, emergency diversion, and aftermath.
- Intro text was made usable on short landscape screens.
- Added joystick dead zone and corrected joystick origin/knob movement.
- Added pointer-cancel/lost-pointer-capture handling for touch controls.
- Added auto-pause when the app/tab is backgrounded.
- Removed a duplicate collision check and shared the collision helper.
- Added game input and level tests.

Reported verification:
- TypeScript and relevant ESLint checks passed.
- Production build passed.
- New game tests: 14/14 passed.
- Existing `src/lib` tests: 59/59 passed.
- Overall `npm test`: same 8/197 OG/PWA scaffold failures as baseline.
- No real Android/device test yet.

Canon correction:
- BOXROOM crashed on Io.
- The wreck visible on Europa is Darren's escape pod, not BOXROOM.

## Phase 3 — approved task, implementation status unverified

JARVIS was instructed to:
1. Add grid-based pathfinding so the creature does not get stuck on walls.
2. Add line-of-sight detection so enemies cannot see through solid walls.
3. Add telegraphed attacks that give the player time to react/dodge.
4. Improve enemy difficulty and combat balance.
5. Keep processing lightweight and mobile performance stable.
6. Do not expand the map or add enemy types yet.
7. Run tests and production build, distinguishing automated tests from device testing.

**Do not mark Phase 3 complete until the actual report, code, and test results are reviewed.**

## Known verification gaps

- No confirmed physical Galaxy A12 test.
- No confirmed Android Chrome performance measurement.
- No verified browser gameplay test from the earlier audit.
- Need confirm exact current branch, commit, and source state before syncing.
