# mods/centered_statbars/

## Purpose

Optional HUD overlay that recenters fantasycore HP/MP/XP (and active-effects) bars. CMake-installed with the game package; not required to play Empyrean.

## Ownership

- Owns `mods/centered_statbars/` only.
- Base menu layouts live in `fantasycore` (and Empyrean `APPEND`s in `empyrean_campaign/menus/`). This mod only overrides the four menu files listed below.

## Local Contracts

- `settings.txt`: `requires=fantasycore`, `game=flare-game`, `version=1.01`, `engine_version_min=0.90`. Description: centered HP/MP/XP bars for fantasycore games.
- Runtime files: `menus/hp.txt`, `menus/mp.txt`, `menus/xp.txt`, `menus/activeeffects.txt`. Each starts with `APPEND` and sets `pos=` / `align=` only.

## Work Guidance


## Verification


## Child DOX Index

- No nested AGENTS.md.
