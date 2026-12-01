# JUPITER: 2011 — Game Design Overview

## High concept

A cinematic science-fiction survival game set around Jupiter's moons and orbital facilities. A failed lunar mission strands a six-person astronaut crew across the Jovian system. The player experiences the aftermath through survival, exploration, hostile encounters, and unsettling first contact.

The game should preserve the unsettling mystery of the original internet creepypasta inspiration while developing its own coherent, serious sci-fi narrative.

## Design pillars

1. **Survival under pressure:** oxygen, supplies, health, ammunition, shelter, and difficult decisions matter.
2. **Atmospheric exploration:** environmental storytelling, radio transmissions, sound, lighting, and limited visibility create tension.
3. **Readable combat:** enemies should be threatening but fair; attacks need tells and counterplay.
4. **Mystery and discovery:** clues should raise meaningful questions. Do not explain mysteries prematurely.
5. **Mobile-first practicality:** the first playable build must run on modest hardware and be controllable on a phone.

## First playable prototype

The initial target is a small, functional mini-game, not the full game.

- One playable character: Darren.
- One compact Europa research-facility/survival level.
- First-person movement.
- Touch joystick and touch camera controls.
- Basic weapon firing and reloading.
- Health and ammunition feedback.
- One enemy encounter with functional AI.
- Collectible supplies and a shelter/objective loop.
- Pause, death, restart, and victory states.
- Browser-playable on Android Chrome if feasible.
- Lightweight visuals and audio suitable for the Galaxy A12 and the Celeron N4120 development laptop.

The initial foundation already contains more than this minimal list; preserve working functionality and improve it incrementally.

## Scope discipline

Do not add a large open world, multiplayer, multiple enemy factions, extensive inventory systems, complex physics, or multiple missions before the first level is stable and enjoyable.

Longer-term target ideas (not promises for the current build):
- multiple weapons;
- three enemy types;
- one boss;
- one complete mission;
- additional locations across Io, Europa, and orbital/atmospheric facilities.

## Technical principles

- Keep dependencies and runtime costs low.
- Avoid expensive post-processing, excessive dynamic lights, heavy shaders, and unnecessary draw calls.
- Prefer simple, predictable systems over complex abstractions.
- Keep input, simulation, rendering, and level data understandable and testable.
- Use deterministic/pure helpers for movement, collision, and other logic where practical.
- Ensure all interactive UI controls perform real actions.
- Treat accessibility and mobile touch ergonomics as core requirements.

## Acceptance criteria for the first mini-build

- The game loads on the target Android browser without a crash.
- The player can move, look, interact, shoot, reload, and complete or fail the objective.
- Touch controls remain responsive through touch release, interruption, and app backgrounding.
- The enemy can navigate the level, detect the player fairly, and attack with readable telegraphs.
- The objective is understandable without external instructions.
- No critical progression blocker exists.
- Build and relevant tests pass.
- Real-device test results are documented separately from automated checks.
