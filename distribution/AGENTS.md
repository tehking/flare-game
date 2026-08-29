# distribution/

## Purpose

Packaging metadata and release helpers for flare-game data. Not loaded as a FLARE mod.

## Ownership

- Owns `distribution/` only.
- Install rules live in root `CMakeLists.txt` (installs `mods/fantasycore`, `mods/empyrean_campaign`, `mods/centered_statbars`, and this folder's AppStream file). Version string in CMake is `1.15` as of the current tree.

## Local Contracts

- `org.flarerpg.Flare.appdata.xml` is AppStream metadata (`org.flarerpg.Flare`). CMake installs it to `share/metainfo`. Keep `<releases>` in sync with packaged versions when doing a release packaging change.
- `screenshot1.jpg` is referenced from root `README`.
- `create_release_tarball.sh` runs `git archive` from the repo root using `git describe --tags`. `.gitattributes` controls what the archive omits (`art_src/`, `tiled/`, language helper scripts).

## Work Guidance

- `CONTRIBUTING.md`: packaging changes should be tested with a local install when possible and should not change runtime game content unless required.
- README packaging split: `flare-engine` (binary) vs `flare-game` (this data). Distributors may omit `art_src/` and `tiled/`.

## Verification


## Child DOX Index

- No nested AGENTS.md.
