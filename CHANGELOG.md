# Godot / Claude Starter Pack - changelog

Pack versions (`VERSION`) are independent of game versions. `main` carries the latest release; releases are tagged `vX.Y.Z`.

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
