# kir-obsidian-adapter

Knowledge Reconciler: Knowledge IR → Obsidian vault.

## What

Projects the canonical [Knowledge Intermediate Representation (KIR)](https://github.com/compile-knowledge/kir)
into an **Obsidian vault** — a directory of interlinked Markdown files with `[[wikilinks]]`,
YAML frontmatter, and optional Dataview annotations.

This is a **one-way reconciler** (desired-state projection), not a bidirectional sync.
Manual edits to generated Obsidian pages may be preserved across re-projections, but
manual vault edits do **not** flow back into the Knowledge IR.

## Architecture

```
Knowledge IR (YAML)
        │
        ▼
  kir-obsidian-adapter
        │
        ▼
  Obsidian vault (Markdown + [[wikilinks]] + Dataview)
```

Performs **no semantic reasoning** — all semantic decisions were already made by the
KIR Knowledge Compiler. This adapter only maps a stable semantic model to Obsidian's
conventions.

## Input

- Path to Knowledge IR directory (YAML files produced by `kir compile`)
- Knowledge IR schema (see [KIR domain models](https://github.com/compile-knowledge/kir/tree/main/src/kir/core/domain/models))

## Output

- Obsidian vault directory:
  - `concepts/` — one `.md` file per Concept
  - `taxonomy/` — namespace/hierarchy pages
  - `conflicts/` — conflict report pages
  - `_index/` — dashboard pages (MOC, stats, graph overview)
  - `.obsidian/` — vault configuration (optional)

## Key Design Decisions

1. **One page per Concept** — each canonical concept becomes an Obsidian note
2. **Relations → [[wikilinks]] + Dataview fields** — directed relations as inline links and queryable frontmatter
3. **Taxonomy → folder hierarchy + tags** — nested folders by taxonomy path; tags in frontmatter
4. **Conflicts → callout blocks + conflict dashboard** — adominition callouts on affected pages; aggregated dashboard
5. **Aliases → frontmatter `aliases`** — Obsidian-native YAML aliases for linking
6. **Dataview annotations** — optional `dv` fields for querying relations, conflicts, and stats
7. **MOC (Map of Content) pages** — auto-generated index pages per taxonomy node

## Dependencies

- Python 3.13+
- ruamel.yaml (reading KIR YAML)
- No KIR source dependency — consumes Knowledge IR YAML as a stable contract

## Status

**Stub** — this repository contains the architectural specification.
Implementation is pending (post-M3).

See [SPEC.md](SPEC.md) for the detailed mapping specification.
