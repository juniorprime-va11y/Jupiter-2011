# Technical Architecture

_Last updated: 2026-12-02. This is a report-derived snapshot, not a substitute for inspecting the actual source._

## Reported stack

- Application framework: TanStack Start
- Server/runtime layer: Nitro
- UI: React
- Language: TypeScript
- 3D rendering/gameplay: Three.js
- Game engine is dynamically imported from the application route.
- Main route and styling reported at `src/routes/index.tsx` and `src/styles.css`.

This is **not** a bare Vite application. Confirm the current package manifest and source tree before changing build configuration.

## Reported module map

- `src/game/engine.ts` — game runtime, rendering and main gameplay integration.
- `src/game/level.ts` — level geometry, collision and level helpers.
- `src/game/audio.ts` — procedural Web Audio.
- `src/game/types.ts` — game types.
- `src/routes/index.tsx` — app route and game loading.
- `src/styles.css` — app and game presentation.
- `src/lib/multiplayer/p2p.ts` — pre-existing multiplayer scaffold; reported unused and deliberately left alone.

The exact module responsibilities must be checked against the pushed source before implementation.

## Reported baseline rendering / level characteristics

- Level grid: 17 × 22.
- Geometry: 5 merged meshes.
- Collision: approximately 180 collision boxes.
- Lighting: 7 point lights plus directional, hemisphere, and ambient lighting.
- Two scene renders per frame (world and weapon viewmodel).
- Renderer reported without antialiasing; pixel-ratio cap 1.25.
- Fog and approximately 140 snow particles.
- Game chunk approximately 575 KB raw / 144 KB gzip in the reported build.

These values are audit observations, not performance guarantees.

## Input and lifecycle

Phase 2 reportedly added:
- centre-aligned joystick measurement;
- 14% dead zone with remaining range rescaled;
- pointer cancel and lost pointer capture handling for joystick, fire, jump, use, and reload;
- touch-look reset on phase changes;
- automatic pause when the browser tab/app is backgrounded.

Verify implementation and behavior on the physical target phone.

## AI / enemy systems

Baseline audit reported:
- direct pursuit with random sidestep;
- enemy could become stuck against level geometry;
- enemy aggro could pass through walls;
- attacks had no warning/telegraph;
- attack range/hit volume and damage needed balancing.

Phase 3 was approved to address pathfinding, line of sight, telegraphed attacks, and encounter balance. Do not assume those changes are complete until source and tests are reviewed.

## Performance requirements

Target hardware:
- HP laptop: Intel Celeron N4120, Intel UHD 600, 4 GB RAM.
- Phone: Samsung Galaxy A12.

Engineering priorities:
1. Stable frame time over visual complexity.
2. Low draw calls, low overdraw, and restrained dynamic lighting.
3. Avoid heavy post-processing and costly per-frame allocations.
4. Keep navigation and collision algorithms predictable and lightweight.
5. Test touch input, lifecycle interruption, and orientation on-device.

## Verification caveat

Earlier audits passed type checks, selected lint checks, and production builds. Chromium could not be downloaded for browser testing, so there were no verified runtime frame-rate, GPU, or physical-device measurements at that time. Keep this distinction explicit in all reports.
