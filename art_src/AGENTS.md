# art_src/

## Purpose

Historical source art (Blender, XCF, and similar) used to produce older runtime images. Not used at runtime and omitted from packaging (`.gitattributes` `art_src/ export-ignore`).

## Ownership

- Owns `art_src/` only.
- Runtime images live under `mods/*/images/` and related mod trees. Newer HD source art is documented as living in flareteam/flare-game-art-src, not this folder.

## Local Contracts

- `README.md`: files here are a historical reference. Many Blender files need Blender 2.7 or earlier. Transition notes: flareteam/flare-game#986.
- Subtrees include `animation_defs/`, `characters/`, `icons/`, `interface/`, `logo/`, `loot/`, `objects/`, `spells/`, `textures/`, `tilesets/`. Treat them as source dumps; do not rewrite binaries unless the task is specifically to regenerate art from these sources.

## Work Guidance

- `CONTRIBUTING.md`: keep large binary changes focused; explain source and license.

## Verification


## Child DOX Index

- No nested AGENTS.md. Do not add per-asset docs under this tree.
