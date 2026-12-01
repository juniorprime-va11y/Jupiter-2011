# Phase 1 — Baseline Audit

_Source: JARVIS audit report shared with ALFRED. Revalidate after the source code is synced._

## Project structure
- TanStack Start + Nitro + React application, not a bare Vite app.
- Three.js + TypeScript game, dynamically imported from the route.
- Reported modules: engine, level, audio, types.
- An unused multiplayer scaffold existed and was left untouched.

## Baseline verification
- TypeScript: passed.
- ESLint on game/routes: passed.
- Production build: passed.
- Tests: 189/197 passed; 8 failures were in existing OG/PWA scaffold tests.
- Reachability checks passed for spawn, supply cache, lab, shelter, and creature start.
- Browser/device test: not completed; Chromium download failed.

## Level / rendering
- 17 × 22 grid.
- 5 merged meshes and 180 collision boxes.
- 7 point lights plus directional/hemisphere/ambient lighting.
- Two renders per frame (world + weapon viewmodel).
- No antialiasing, pixel ratio capped at 1.25, fog, approximately 140 snow particles.
- Procedural Web Audio for footsteps, weapon, hurt, heartbeat, and growl.
- Distant ambience, radio, and surface-specific footsteps not present in the audited baseline.

## Enemy baseline
- 100 HP; each shot dealt 34 damage, requiring 3 shots.
- Enemy speed 3.35 m/s; player speed 4.55 m/s.
- Instant 20-damage attack at 1.55 m with no telegraph.
- Hit cylinder was substantially larger than visible body.
- Straight chase plus random sidestep.
- Pathing stalled at an ice-field obstacle near approximately (-11, 19), failing to reach the player after 60 seconds.
- Aggro could pass through walls at 6.2 m.

## Input / mission feedback
- Touch joystick had no dead zone.
- Knob position was measured relative to touch-down rather than the joystick centre.
- Mission feedback and objective guidance were thin.

## Required follow-up
- Re-run checks on the source after it is pushed here.
- Confirm the eight OG/PWA failures remain baseline or have been fixed.
- Test the actual game in a browser and on the Galaxy A12.
