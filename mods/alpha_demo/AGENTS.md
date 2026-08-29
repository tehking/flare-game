# mods/alpha_demo/

## Purpose

The original alpha Flare campaign. Playable (`enable_playgame=1`) but not installed by root `CMakeLists.txt`. Requires fantasycore.

## Ownership

- Owns `mods/alpha_demo/` only.
- Shared fantasy assets come from `fantasycore`. Tiled sources: `tiled/alpha_demo/`. `devlab` and `minicore_alpha` depend on this mod.

## Local Contracts

- `settings.txt`: `requires=fantasycore:0.90:0`, `game=flare-game`, `version=1.0.03`, `engine_version_min=1.11.83`.
- `engine/gameplay.txt` sets `enable_playgame=1`. `engine/misc.txt` uses `APPEND`, `save_prefix=flare0.19`, `currency_id=10`.
- Trees: `maps/`, `quests/`, `npcs/`, `items/`, `powers/`, `enemies/`, `loot/`, `animations/`, `cutscenes/`, `images/`, `soundfx/`, `languages/`, `engine/`.
- Transifex resource `alpha_demo-data-pot` → `languages/data.<lang>.po`.

## Work Guidance

- Map layout: same Tiled export workflow as Empyrean (`tiled/README.md`). Export into `maps/` here.

## Verification


## Child DOX Index

- No nested AGENTS.md.
