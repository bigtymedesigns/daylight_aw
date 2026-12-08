# Daylight_aw – HANDOFF (2026-12-08, 1.2.0 ready to commit)

Holds only "now"; overwritten each checkpoint/stage close, older versions live in git history.
Decision history: `CHANGELOG.md` (public, per version) and `docs/BUILD_SPEC.md`. Stage files of 1.1: `docs/claude/_archive/`. Working rules: `CLAUDE.md` (repo root).

## Status
- 1.1.0 is released with its three zips (tag `v1.1.0`, the 1.1.0 tag mix-up is fixed).
- **1.2.0 prepared locally, not committed yet**: 534 effects. New: Meltdown (Airwindows 2026-11-27, Dynamics). 5 info texts updated
  (BezEQ4, Meltdown, PunchyDeluxe2, Weave, WoodenChest). Airwindows Consolidated pin d5f0b93, which has no code changes to other effects.
  JUCE 8.0.15 → 8.0.18-security. The release job now accepts tags without "v". `tools/sync_upstream.py` now copies in effects that are new in the manifest.
- Verified on bigfish: Release build OK, `DaylightTests --snapshots`: 7136 checks, 0 failed (incl. Meltdown null test). Manual rebuilt (534 effects, 1.2.0).
- Work happens in Claude Code on Johan's PC. Toolchain + build/test commands: `CLAUDE.md`. The local `build/` folder holds the compiled effects.
- Manual tools: Chromium for Playwright is installed for Johan's user (`AppData\Local\ms-playwright`, v1255 = playwright 1.65); the Python package goes in a temporary venv.

## Next step
Johan commits + pushes → CI green → release `v1.2.0` on github.com (`docs/RELEASING.md`) → Claude checks the zips.
Share link: https://github.com/bigtymedesigns/daylight_aw/releases/latest

## Open items
- Later ideas: MIDI learn (see archived 1.1 plan, "Later"); Mac signing/notarisation (friend).
- Upstream has no Airwindopedia text yet for 13 effects (e.g. PointyDeluxe2, ConsoleX3); they arrive with later syncs.

## Johan's to-dos
- Commit + push 1.2.0, wait for green Actions, then publish release `v1.2.0` (paste the CHANGELOG 1.2.0 section).
- REAPER check of Meltdown and a quick listening test.

## Starter line
*"Daylight_aw: next Airwindows update. Read CLAUDE.md and docs/claude/HANDOFF.md; confirm status and next step in 2–3 lines before you start."*
