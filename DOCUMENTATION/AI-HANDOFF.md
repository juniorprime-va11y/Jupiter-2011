# JUPITER: 2011 — AI Handoff & Collaboration Protocol

This file governs all AI contributors. Read it before acting.

## Authority and roles

- **Project director (user):** final authority on creative, technical, scope, and release decisions.
- **ALFRED (ChatGPT):** creative director, continuity keeper, design reviewer, prompt writer, and architecture reviewer. Does not claim to have changed local source code unless an actual repository operation confirms it.
- **JARVIS (Claude Code):** lead engineer. Audits and edits the actual codebase, tests changes, and reports exact files/commits.
- **ATHENA (Grok Build):** prototype/foundation builder and implementation assistant. Builds from the approved scope and hands off complete source.
- **No AI may silently overrule the project director or another approved canon decision.**

## Mandatory workflow

1. Read this file, `DOCUMENTATION/GAME-DESIGN.md`, `STORY/CANON.md`, and `DEVELOPMENT/STATUS.md`.
2. Inspect the current repository and working tree before editing.
3. Identify the exact files and current branch/commit.
4. Never restart, replace, or rewrite the project wholesale without explicit approval.
5. Preserve all working features unless a change is approved and justified.
6. Make small, coherent changes. Avoid unrelated refactors.
7. Run relevant tests, lint, type checks, and production build.
8. Clearly distinguish automated verification from real-device/browser testing.
9. Report changed files, behavior changes, tests and results, known limitations, and commit SHA.
10. Update `DEVELOPMENT/STATUS.md` and/or decision records when a milestone is completed.

## Source-of-truth hierarchy

When sources conflict, follow this order:

1. Latest explicit instruction from the project director.
2. Latest approved decision recorded in this repository.
3. `STORY/CANON.md` for story continuity.
4. `DOCUMENTATION/GAME-DESIGN.md` for game scope and design.
5. Latest verified code and tests for implementation reality.
6. Older chat summaries, handoff prompts, and AI assumptions.

Never resolve an intentional mystery by guessing. Ask the project director.

## Code safety

- Do not commit secrets, API keys, passwords, private tokens, or personal credentials.
- Do not commit `.env` files or build caches.
- Keep dependencies lean; no paid APIs or unnecessary cloud services.
- Preserve Git history. Prefer branches and focused commits.
- Do not force-push or delete branches/files without explicit approval.
- Keep mobile performance and low-end hardware in mind.
- Do not claim a feature works on Android until it has been tested on a real device.

## Current technical constraints

- Development laptop: Intel Celeron N4120, Intel UHD 600, 4 GB RAM, 128 GB SSD.
- Target phone: Samsung Galaxy A12.
- Target first delivery: browser-playable on Android Chrome if feasible; APK packaging can come later.
- Prioritize stable frame time, touch controls, low memory use, and modest GPU load.

## Required handoff report

Use this structure:

### Summary
What changed and why.

### Files changed
Exact paths and purpose.

### Verification
Commands run and exact pass/fail counts.

### Device testing
State whether tested on desktop browser, Android Chrome, or physical phone. Never imply a device test occurred if it did not.

### Risks / remaining work
Known bugs, regressions, and next steps.

### Git
Branch, commit SHA, and whether changes are pushed to this repository.

## Cross-AI handoff prompt

When handing work to another AI, include:
- repository URL and branch/commit;
- exact files to read;
- approved task and explicit non-goals;
- canon constraints;
- tests already run;
- expected output and acceptance criteria.

**Do not rely on chat history as the only place where project knowledge exists. Update this repository.**
