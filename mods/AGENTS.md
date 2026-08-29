# mods/

## Purpose

Shipped FLARE game mods for Empyrean Campaign and related content packs. The engine loads these directories as overlay mods. This is the runtime data tree.

## Ownership

- Owns every directory under `mods/`.
- Direct child docs own one mod each.
- Engine `default` mod is not owned here. It lives in tehking/flare-engine (`mods/default`). A checkout copied into `mods/default` is gitignored.

## Local Contracts

- Each mod is a directory with `settings.txt`. That file is the mod identity: `description`, `requires`, `game`, `version`, `engine_version_min` when present.
- Playable Empyrean stack: engine `default` + `fantasycore` + `empyrean_campaign`. Enable those last two in the engine Mods tab. Engine docs: flare-engine `README.engine.md` / `INSTALL.engine.md`.
- `CMakeLists.txt` installs `fantasycore`, `empyrean_campaign`, and `centered_statbars` into `${DATADIR}/mods`. `alpha_demo`, `devlab`, `minicore`, and `minicore_alpha` are in-tree but not installed by that CMake package.
- Later mods overlay earlier ones. `requires=` in `settings.txt` names required mods (and optional version pins). Files that start with `APPEND` merge into the same-path file from a required mod instead of replacing it. `INCLUDE path` pulls another data file in-mod.
- Data files are INI-style text unless they are binary assets (`png`, `ogg`, fonts). Paths inside data are mod-relative (for example `tileset=tilesetdefs/tileset_grassland.txt`, `intermap=maps/arrival.txt`).
- Do not add a `default` mod here. If an engine `default` copy is needed for local testing, leave it untracked.

## Work Guidance

- `CONTRIBUTING.md`: preserve formatting; prefer nearby naming; update every reference when moving assets; do not mix unrelated content in one change.
- Translations: `.po` / `.pot` under each translating mod's `languages/`. Transifex resources in `.tx/config` cover `empyrean_campaign`, `fantasycore`, and `alpha_demo`. Changing English strings has translation impact; do not mass-edit `.po` files unless doing a translation update. `languages/readme.txt` is a pot/po refresh script (`data.pot` via `./xgettext.py` when that helper is present).
- Maps: edit Tiled sources under `tiled/`, export Flare `*.txt` into the matching `mods/*/maps/`. `.gitignore` ignores `mods/*/scripts/tiled/` (Tiled-generated scripts).

## Verification


## Child DOX Index

- [fantasycore/AGENTS.md](fantasycore/AGENTS.md) — shared isometric fantasy assets and base engine UI/tileset config. Required by the Empyrean play stack.
- [empyrean_campaign/AGENTS.md](empyrean_campaign/AGENTS.md) — Empyrean campaign: maps, quests, NPCs, items, powers, enemies. The primary playable game.
- [centered_statbars/AGENTS.md](centered_statbars/AGENTS.md) — optional HUD overlay; CMake-installed with the game package.
- [alpha_demo/AGENTS.md](alpha_demo/AGENTS.md) — original alpha campaign. Playable, not CMake-installed.
- [devlab/AGENTS.md](devlab/AGENTS.md) — in-game mapping tutorial for modders. Requires fantasycore and alpha_demo.
- [minicore/AGENTS.md](minicore/AGENTS.md) — half-scale fantasycore overlay.
- [minicore_alpha/AGENTS.md](minicore_alpha/AGENTS.md) — half-scale alpha_demo overlay; requires alpha_demo and minicore.
