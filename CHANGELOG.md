# Godot / Claude Starter Pack - changelog

Pack versions (`VERSION`) are independent of game versions. `main` carries the latest release; releases are tagged `vX.Y.Z`.

## [1.5.0] - 2026-12-16
- **Guideline 13, Dev Center conventions (M012):** commission headline at the start of each task, `docs/MILESTONES.md` with `## Current` and `## Planned` (user-named milestones only, never invented), optional artwork `.frogbox/icon.png` and `.frogbox/gameplay.jpg` from existing material. Guidelines version 1.5. Canonical text: GameDevTracker `docs/DEVELOPMENT_CONVENTION.md`.
- New `docs/MILESTONES.md` seed.
- Status reporting pinned to GameDevTracker `gdt-v0.2.4` (encrypted commission headline). Games move to it by re-running `tools/tracker.ps1`.

## [1.4.0] - 2026-12-15
- **Guideline 12, GitHub sync (mandatory, M008):**
  - work only in a GitHub-connected clone;
  - before the first edit, a one-line sync check;
  - fast-forward only; stop on divergence;
  - never overwrite local work or force-push.

  Guideline 6 now also pushes completed work, and the `CLAUDE.md` checklist runs the check first. Guidelines version 1.4. Canonical text: GameDevTracker `docs/DEVELOPMENT_CONVENTION.md`.
- Status reporting pinned to GameDevTracker `gdt-v0.2.3`: interrupted or killed test runs are recorded as `aborted`, never as failures. Games move to it by re-running `tools/tracker.ps1`.
- README links the GameDevTracker operations handover.

## [1.3.2] - 2026-12-15
- Operational rollout (M007): the README links the GameDevTracker machine setup (token per machine; none on the web). Tracker pin unchanged (`gdt-v0.2.2`).

## [1.3.1] - 2026-12-15
- Status reporting pinned to GameDevTracker `gdt-v0.2.2`. Its `CLAUDE.md` block carries the standard Claude Code on the web startup: attach the tracker repository once, then flush. Guideline 11 and the README mention it.

## [1.3.0] - 2026-12-15
- GameDevTracker status reporting (milestone M004):
  - `tools/tracker.ps1` installs, upgrades, disables or enables it in a game, at the release pinned in `tools/gamedevtracker.json` (`gdt-v0.2.1`), using that release's own installer. Nothing is vendored and no token is needed.
  - Guideline 11: run headless tests (`--kind test`) and validation (`--kind check`) through the reporter. Exports are reported only when approved.
- Versioned distribution: `VERSION`, this changelog, release tags.

## [1.2.0] - 2026-11
- Guidelines, design workflow and conventions v1.2 (merged pull request 1).
