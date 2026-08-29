# mods/empyrean_campaign/

## Purpose

The Empyrean Campaign playable game: story maps, quests, NPCs, classes, items, powers, enemies, and campaign engine overrides. Primary content pack for this repository.

## Ownership

- Owns `mods/empyrean_campaign/` only.
- Shared art, tilesetdefs, fonts, and base UI come from `fantasycore`. Do not duplicate those assets here without a campaign-specific reason.
- Tiled sources for these maps: `tiled/empyrean_campaign/` plus tileset folders (`tiled/grassland/`, `tiled/dungeon/`, `tiled/cave/`, `tiled/snowplains/`, `tiled/ruins/`, `tiled/iron_labyrinth/`). Runtime maps stay in `maps/` here.

## Local Contracts

- `settings.txt`: `requires=fantasycore:1.15`, `game=flare-game`, `version=1.15.01`, `engine_version_min=1.14.280`.
- `engine/gameplay.txt` sets `enable_playgame=1` (this mod is a playable game). `engine/misc.txt` uses `APPEND`, `save_prefix=empyrean`, `currency_id=1`. Saves go under `saves/empyrean/` in engine user data.
- Hero classes are `engine/classes.txt`: Brute, Scout, Adept. Other campaign engine files include `combat.txt`, `damage_types.txt`, `elements.txt`, `equip_flags.txt`, `font_settings.txt`, `fow_mask.txt`, `icons.txt`, `loot.txt`, `stats.txt`, `titles.txt`, `xp_table.txt`. Several start with `APPEND`.
- New game loads `maps/spawn.txt`, which `intermap`s to `maps/arrival.txt` at `20,20`. Runtime maps are Flare `*.txt` with `[header]` (size, isometric tiles, `tileset=tilesetdefs/...`, `hero_pos`, `title`) then layers and events. Do not invent map or quest flag names; reuse statuses already referenced by maps, NPCs, and `quests/`.
- `quests/` is numbered quest-log files (`0000_empyrean.txt` through `0110_martigan.txt`). Each file has `name`, `complete_status`, and `[quest]` blocks gated by `requires_status` / `requires_not_status`.
- `npcs/` are INI NPC defs (portrait, animations, optional vendor stocks, `[dialog]` topics). `enemies/` are per-creature files; many `INCLUDE` a file under `enemies/base/`. `items/items.txt` and `powers/powers.txt` compose catalogs via `INCLUDE` of `items/categories/` and `powers/categories/`. `loot/` holds drop and trader tables. `scripts/` holds campaign scripts (`crafting/`, `dev/`, `maps/`, `powers/`).
- `tilesetdefs/tileset_ruins.txt` is campaign-specific; grassland/dungeon/cave/snowplains defs live in fantasycore.
- `languages/` is the Empyrean Transifex resource (`empyrean-data-pot`).

## Work Guidance

- Map layout: follow `tiled/README.md` and `tiled/AGENTS.md`. Export `*.txt` into `maps/` here. Keep Tiled sources in sync when layout changes.
- `enemies/docs/ranged_behavior.txt` is in-tree notes for ranged enemy fields (`chance_pursue`, `chance_flee`, `threat_range`, and related). Use it when editing ranged enemies; it is not an engine spec.
- Balance, quest flags, item IDs, and power IDs are coupled. Trace existing IDs and `emp_*` status names in this mod before adding new ones.

## Verification


## Child DOX Index

- No nested AGENTS.md. Subfolders (`maps/`, `quests/`, `npcs/`, `items/`, `powers/`, `enemies/`, `loot/`, `scripts/`, `languages/`, `engine/`) stay under this contract. Do not document unverified quest or map plot contracts.
