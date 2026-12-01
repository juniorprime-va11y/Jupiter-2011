# JUPITER: 2011

**A cinematic sci-fi survival game.** This repository is the shared source of truth for the project across ALFRED (creative direction), JARVIS (engineering), ATHENA (prototype/build), and the project director (final authority).

> **Current priority:** Build and test a small, playable Android-compatible prototype first. Expand only after the core loop is reliable.

## Start here

1. [Project constitution & AI handoff](DOCUMENTATION/AI-HANDOFF.md) — roles, rules, and how to work safely.
2. [Game design overview](DOCUMENTATION/GAME-DESIGN.md) — premise, gameplay pillars, current prototype scope.
3. [Story canon](STORY/CANON.md) — authoritative continuity; do not contradict it.
4. [Characters & factions](STORY/CHARACTERS-FACTIONS.md) — established people and species.
5. [Development status](DEVELOPMENT/STATUS.md) — what exists, what was audited, and known limitations.
6. [Roadmap](DEVELOPMENT/ROADMAP.md) — next milestones.

## Repository layout

- `DOCUMENTATION/` — design, architecture, production rules, and AI handoff.
- `STORY/` — canon, characters, factions, locations, and narrative continuity.
- `DEVELOPMENT/` — status, audits, roadmap, testing notes, and decisions.
- `GAME/` — reserved for the actual playable game source when it is pushed from the development machine.

## Important status note

This repository currently contains **project documentation**, not the playable game source. The game source remains in the existing local development project and must be pushed into this repository by JARVIS or from the development machine. Do not represent the code as backed up until that push is verified.

## Working rule

Every AI must read the handoff guide and relevant canon before making changes. Preserve working code, preserve established story facts, make incremental changes, run checks, and document what changed. The project director has final say.
