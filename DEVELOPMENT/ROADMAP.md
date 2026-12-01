# Development Roadmap

## Phase 0 — Central project documentation
- [x] Create a separate GitHub repository.
- [x] Establish AI roles and handoff rules.
- [x] Record story canon and current prototype status.
- [ ] Push the actual playable source code.
- [ ] Verify a clean clone/build from this repository.

## Phase 1 — Baseline audit
- [x] JARVIS audited existing app structure and gameplay baseline (report supplied in chat).
- [x] Record baseline tests and limitations.
- [ ] Reconfirm against the source after it is pushed.

## Phase 2 — Mobile controls and continuity fixes
- [x] Intro wording corrected to match canon.
- [x] Joystick dead zone and centre alignment.
- [x] Pointer interruption/release handling.
- [x] Background auto-pause.
- [x] Collision helper cleanup and tests.
- [ ] Verify on physical Android phone.

## Phase 3 — Enemy AI and combat
- [ ] Grid-based pathfinding.
- [ ] Line-of-sight checks.
- [ ] Telegraph enemy attacks and provide player counterplay.
- [ ] Rebalance encounter difficulty.
- [ ] Automated tests and production build.
- [ ] Physical Android playtest.
- [ ] Review JARVIS report and commit.

## Phase 4 — First playable quality pass
- [ ] Fix critical bugs and progression blockers.
- [ ] Improve objective clarity and feedback.
- [ ] Tune touch sensitivity and control layout on device.
- [ ] Profile performance on Galaxy A12 and low-spec laptop.
- [ ] Confirm restart/pause/victory/death flows.
- [ ] Create a tagged prototype milestone.

## Phase 5 — Visual/audio polish
Only after the core loop is stable:
- [ ] Improve lighting and atmosphere within GPU budget.
- [ ] Add distant creature ambience and radio cues.
- [ ] Add surface-specific footsteps and useful hit-direction feedback.
- [ ] Tune sound levels and mobile audio behavior.

## Phase 6 — Expansion
Only after the first mission is reliably playable:
- [ ] Additional weapon(s).
- [ ] Additional enemy types.
- [ ] Boss encounter.
- [ ] Additional missions and locations.
- [ ] Consider APK packaging after browser playability is proven.

## Release gate

A phase is complete only when:
1. The code is pushed to this repository.
2. Tests/build results are recorded.
3. Known limitations are documented.
4. Any device-test claims are backed by an actual device test.
5. The project director approves the milestone.
