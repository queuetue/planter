# Workspace Lineage — old-plant → 8-repo → rebuild / intermediary / big-planter

This chapter maps the *workspace reorganizations* that carried the "planter"
concepts forward. These directories are the engine lineages, not the
coordination-plane lineage specifically, but they explain where the crates that
became big-planter and micro_planter came from.

## The lineage directories

| Dir | Git | First commit | Last commit | Role |
|-----|-----|-------------|-------------|------|
| `old-plant/plantangenet` | yes (18) | 2026-06-07 "What A Mess!" | 2026-06-12 "Migrating crates" | Original unified monorepo workspace (root Cargo workspace + crates/) |
| `intermediary-plantangenet` | yes (38) | 2026-06-13 "Initial import" | 2026-06-14 | The 8-repo unified workspace (git submodules: atom, core, domains, engine, forge, knat, runner, waldo) |
| `rebuild` | no .git (snapshot) | files 06-08 → 06-19 | — | Multi-repo target workspace (same 8 upstream repos, per-dir independent) |
| `big-planter` | yes (31 + test-runner) | 2026-06-20 | 2026-07-11 | Fresh flat `source/` cargo workspace — crate-by-crate rebuild |
| `plantangenet/client` | no .git | files 06-20 → 06-24 | — | Greeter UI leftover |
| `save-plantan` | yes (9) | 2026-07-12 | 2026-07-16 | Discarded UI experiment (avatars, ACL, shad); working tree emptied |

## The split architecture

The `intermediary-plantangenet` AGENTS.md states the canonical relationship:

> "The `rebuild/` layout is the **target architecture** — the reorganization
> that splits the monorepo-workspace into independently buildable per-area
> workspaces. The `plantangenet/` layout is the original unified workspace that
> predates the split."

- **unified workspace**: one root Cargo.toml, single Cargo.lock, git submodules
  of 8 repos (`atom core domains engine forge knat runner waldo`) from Forgejo
  `10.43.215.105:3000/plantangenet/`.
- **multi-repo (rebuild)**: each area is its own Cargo workspace; cross-workspace
  deps resolved via `.cargo/config.toml [patch.*]`; plus `ernst/` (narrative
  placeholder) and `redacted/` (cold storage).
- **big-planter** is a *third* branch-that-won: a fresh flat `source/` workspace
  "rebuilt crate-by-crate" (Jun 20–Jul 11), which is the tree that
  `old/planter` README names as the monolith being rebuilt into the distributed
  system.

> Two layouts check out the **same eight upstream repositories** … Use this
> layout when you want a unified build. Use this layout when you want
> independent workspace builds. Never edit files in both layouts
> simultaneously without reconciling.

This is why so many docs across the surviving trees reference the same eight
upstream repos: the *content* moved through the 8-repo split; big-planter is a
parallel flat re-materialization of that content.