# DOX framework

- DOX is highly performant AGENTS.md hierarchy installed here
- Agent must follow DOX instructions across any edits

## Core Contract

- AGENTS.md files are binding work contracts for their subtrees
- Work products, source materials, instructions, records, assets, and durable docs must stay understandable from the nearest applicable AGENTS.md plus every parent AGENTS.md above it

## Read Before Editing

1. Read the root AGENTS.md
2. Identify every file or folder you expect to touch
3. Walk from the repository root to each target path
4. Read every AGENTS.md found along each route
5. If a parent AGENTS.md lists a child AGENTS.md whose scope contains the path, read that child and continue from there
6. Use the nearest AGENTS.md as the local contract and parent docs for repo-wide rules
7. If docs conflict, the closer doc controls local work details, but no child doc may weaken DOX

Do not rely on memory. Re-read the applicable DOX chain in the current session before editing.

## Update After Editing

Every meaningful change requires a DOX pass before the task is done.

Update the closest owning AGENTS.md when a change affects:

- purpose, scope, ownership, or responsibilities
- durable structure, contracts, workflows, or operating rules
- required inputs, outputs, permissions, constraints, side effects, or artifacts
- user preferences about behavior, communication, process, organization, or quality
- AGENTS.md creation, deletion, move, rename, or index contents

Update parent docs when parent-level structure, ownership, workflow, or child index changes. Update child docs when parent changes alter local rules. Remove stale or contradictory text immediately. Small edits that do not change behavior or contracts may leave docs unchanged, but the DOX pass still must happen.

## Hierarchy

- Root AGENTS.md is the DOX rail: project-wide instructions, global preferences, durable workflow rules, and the top-level Child DOX Index
- Child AGENTS.md files own domain-specific instructions and their own Child DOX Index
- Each parent explains what its direct children cover and what stays owned by the parent
- The closer a doc is to the work, the more specific and practical it must be

## Child Doc Shape

- Create a child AGENTS.md when a folder becomes a durable boundary with its own purpose, rules, responsibilities, workflow, materials, or quality standards
- Work Guidance must reflect the current standards of the project or user instructions; if there are no specific standards or instructions yet, leave it empty
- Verification must reflect an existing check; if no verification framework exists yet, leave it empty and update it when one exists

Default section order:

- Purpose
- Ownership
- Local Contracts
- Work Guidance
- Verification
- Child DOX Index

## Style

- Keep docs concise, current, and operational
- Document stable contracts, not diary entries
- Put broad rules in parent docs and concrete details in child docs
- Prefer direct bullets with explicit names
- Do not duplicate rules across many files unless each scope needs a local version
- Delete stale notes instead of explaining history
- Trim obvious statements, repeated rules, misplaced detail, and warnings for risks that no longer exist

## Closeout

1. Re-check changed paths against the DOX chain
2. Update nearest owning docs and any affected parents or children
3. Refresh every affected Child DOX Index
4. Remove stale or contradictory text
5. Run existing verification when relevant
6. Report any docs intentionally left unchanged and why

## User Preferences

- This is tehking's development fork of Empyrean Campaign data (https://github.com/tehking/flare-game). Upstream is flareteam/flare-game.
- The C++ engine is a separate repo: tehking/flare-engine (upstream flareteam/flare-engine). This repo is game data, maps, mods, translations, and packaging. Do not treat it as the runtime.
- Running the game uses an engine binary plus mods: engine `default` + this repo's `fantasycore` + `empyrean_campaign`. The `default` mod is not in this tree; it ships with the engine. `.gitignore` ignores a local `mods/default` copy used for testing.
- Art, maps, and translations are large durable assets. Do not rewrite them unless the task is specifically to change that content. Keep edits to the smallest practical set of files.
- Art and data in this repo are CC-BY-SA 3.0 or later unless a file notes otherwise. Engine code is GPL-3.0-or-later and lives in the engine repo.
- Engine bugs and engine features belong in flare-engine. Campaign, art, data, translation, packaging, and mod issues belong here.

## Work Guidance

- Follow `CONTRIBUTING.md` and `.editorconfig` (UTF-8, CRLF for most files; 2-space indent for Markdown and `CMakeLists.txt`).
- Most game data is INI-style text. Preserve existing line endings, quoting, and nearby naming patterns.
- Do not rename or move assets unless every reference is updated.
- Keep pull requests focused. Do not mix content, balance, art, translation, and packaging in one change.
- Runtime maps live under `mods/*/maps/`. Tiled sources live under `tiled/`. If map layout changes, keep the exported runtime map and Tiled source in sync.
- Translation files live under each mod's `languages/`. Transifex config is `.tx/config`. Do not manually rewrite all `.po` files unless the task is a translation update.
- `CMakeLists.txt` is the install/packaging entry at repo root. Runtime packaging files live in `distribution/`. `art_src/` and `tiled/` are not used at runtime and are `export-ignore` in `.gitattributes`.

## Verification


## Child DOX Index

- [mods/AGENTS.md](mods/AGENTS.md) — shipped FLARE mods, overlay order, and default-mod wiring. Owns every `mods/<name>/` tree.
- [tiled/AGENTS.md](tiled/AGENTS.md) — Tiled project, tileset templates, automapping rules, and editor tilesheets. Not loaded by the engine.
- [distribution/AGENTS.md](distribution/AGENTS.md) — AppStream metadata, screenshot used by README, release tarball script.
- [art_src/AGENTS.md](art_src/AGENTS.md) — historical non-runtime art sources. Not part of the playable install.

Root-owned (no child doc): `README` / `README.md`, `CONTRIBUTING.md`, `CREDITS.txt`, `LICENSE.txt`, `CMakeLists.txt`, `.editorconfig`, `.gitattributes`, `.gitignore`, `.mailmap`, `.tx/config`.

No `docs/` directory exists. Human docs are the root files above plus `tiled/README.md`. There is no CI config in this repo.
