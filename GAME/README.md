# Game Source

This directory is reserved for the playable game project.

**The actual game source has not yet been pushed here.** Do not mistake this placeholder for a playable build.

## Sync instructions for JARVIS / developer

1. Inspect the actual working project and confirm the correct repository/branch.
2. Review `.gitignore` and exclude secrets, `.env`, dependencies, build output, caches, and local machine files.
3. Preserve the existing source and Git history where practical. Do not overwrite the project with a documentation-only copy.
4. Push the current known-good game source into this repository, preferably under `GAME/` if retaining the docs at repository root. If moving the whole project root is safer, propose the layout first.
5. Include package manifests, lockfile, source, tests, assets, and required config.
6. Verify a clean install, tests, type checks, lint, and production build from a fresh clone.
7. Record the commit SHA and commands/results in `DEVELOPMENT/STATUS.md`.

Expected known stack from prior audit: TanStack Start + Nitro + React + Three.js + TypeScript. Confirm before acting.
