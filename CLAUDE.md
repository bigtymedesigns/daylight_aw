# Daylight_aw – working rules for Claude Code

Project context: `docs/claude/HANDOFF.md` (status, next step, open items). Read it first each session.
Public docs: `README.md` (repo map, update routine), `docs/BUILD_SPEC.md`, `docs/TESTING.md`, `docs/RELEASING.md`.
Decision history: `CHANGELOG.md` (public, per version) + the current stage decision log in `docs/claude/`.

## Rules
Never copy global rules here; point to the global file.
Shared rules (Yes/No, small tweaks, tests, hand-over checklist, commits and new chats, stage routine): the global `~/.claude/CLAUDE.md`. Daylight_aw specifics:
- Johan-only checks: REAPER checklist, listening, Mac/AU, CI.
- Any change that could alter sound is never a small tweak (sound must stay bit-identical to the original Airwindows code).
- This repo is public (AGPL). Nothing private goes in it; `docs/claude/` is visible to everyone once pushed.
- Decision log: the current stage log in `docs/claude/`; stage close merges it, archives to `docs/claude/_archive/`.

## Project specifics
- Toolchain (checked 2026-11-26): VS Build Tools 2022 17.14 (MSVC 14.44, Windows SDK 10.0.26100), CMake 3.31 + Ninja bundled with it, Python 3.15, Git. Same generator as CI (`windows-2022`). CMake is **not on PATH**: use the full path below or a "Developer PowerShell for VS 2022".
  `$cmake = "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe"`
- Build:
  1. `python tools/gen_effects.py` (after any manifest/layout change; CI checks with `--check`)
  2. `& $cmake -S . -B build -G "Visual Studio 17 2022" -A x64`
  3. `& $cmake --build build --config Release --parallel --target Daylight_aw_VST3 DaylightTests`
  First configure downloads JUCE 8.0.18-security; a full build compiles 531 effect units (long – run in the background).
- Test: `.\build\DaylightTests_artefacts\Release\DaylightTests.exe` (null tests, state, layouts). Snapshots: add `--snapshots snapshots`. pluginval, sanitizers, TSan and auval run only in CI (`.github/workflows/build.yml`).
- Output: `build\Daylight_aw_artefacts\Release\VST3\Daylight_aw.vst3` (Johan installs to `C:\Program Files\Common Files\VST3\` himself).
- Key paths: `manifest/effects.json` (effect list + `release` block), `layouts/`, `themes/`, `src/` (`dsp`, `gui`, `PluginProcessor.*`), `tests/`, `tools/`, `third_party/airwin_consolidated` (never edit the Airwindows DSP).
- Never rename or remove an effect `id` or reorder parameter slots; old sessions depend on them.
- Release steps: `docs/RELEASING.md` (version in `CMakeLists.txt` and manifest `release` must match; rebuild the manual).
