# mods/minicore/

## Purpose

Half-scale overlay for fantasycore (smaller isometric tiles and related UI). Not CMake-installed.

## Ownership

- Owns `mods/minicore/` only.
- Requires `fantasycore`. `minicore_alpha` requires this mod as well.

## Local Contracts

- `settings.txt`: `requires=fantasycore`, `game=flare-game`. Description: a half-scale version of the fantasycore mod.
- `engine/tileset_config.txt` sets isometric `tile_size=32,16` (fantasycore uses `192,96`). Other overlay files: `engine/font_settings.txt`, `engine/loot.txt`, `engine/resolutions.txt`, `engine/tooltips.txt`, plus `animations/`, `images/`, `menus/`, `tilesetdefs/`.

## Work Guidance


## Verification


## Child DOX Index

- No nested AGENTS.md.
