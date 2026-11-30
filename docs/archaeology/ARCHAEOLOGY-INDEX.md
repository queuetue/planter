# Planter — Historic Visions Catalog

This workspace holds the consolidated catalog of the previous "Planter" visions
and their reorganizations. `micro_planter` (the current coordination plane,
now living in `~/src/janet/crates/micro_planter`) was extracted from these
lineages; this catalog records what each vision was, where it lived, what it
contributed, and how the projects flowed into one another.

The name "planter" has been reused at least three times for very different
systems:

1. **Bundle packager** (`~/src/planter` conceptually, Mar–Apr 2026) —
   deterministic content packaging for Janet. Survives as `plant_bundle`.
2. **The big-planter monolith** (Jun–Jul 2026) — Plantangenet simulation
   engine rebuilt crate-by-crate. The "monolith being rebuilt as the
   distributed system."
3. **Planter coordination plane** (`micro_planter`, Jul 2026 → now) — the
   distributed clock/frames/dust/storage/bridge coordinator. Currently inside
   `~/src/janet`; this empty workspace is its aspirational standing home.

Related-but-separate names: **plantangenet** (the 8-repo Plantangenet engine
workspace and later the TypeScript UI monorepo), **rebuild** (multi-repo
workspace target), **VOOB / Janet / Portal** (domain/coordination roles in the
distributed story).

---

## Provenance of this catalog

- Authored 2026-11-30 in `~/src/planter` (README + `docs/`), imported here
  under `docs/archaeology/` on branch `review/archaeology-catalog`, keeping the
  upstream Planter executable README at the repo root.
- The Big Planter → Micro Planter lineage evidence and the unresolved
  authorship direction (the **two 2026-07-12 imports**) are preserved in
  [`07-open-questions.md`](07-open-questions.md) #9 and Era 3 notes.

## Catalog contents

| Document | Covers |
|----------|--------|
| [`01-bundle-packager-era.md`](01-bundle-packager-era.md) | Era 1: `planter` as a deterministic bundle packager (Mar–Apr 2026) and its `plant_bundle` descendants |
| [`02-plantangenet-workspace-reorg.md`](02-plantangenet-workspace-reorg.md) | workspace lineage: old-plant monorepo → 8-repo split → rebuild / intermediary-plantangenet / big-planter |
| [`03-big-planter-monolith.md`](03-big-planter-monolith.md) | Era 2: the big-planter monolith (Jun–Jul 2026): atom/frame/forge/runner, MCP, KNAT, audio/VOOB |
| [`04-coordination-plane-extraction.md`](04-coordination-plane-extraction.md) | Era 3: old/planter coordination-plane extraction (Jul 2026): `micro_planter`, mandates, ACL, TOPU, SDK |
| [`05-plantangenet-typescript-era.md`](05-plantangenet-typescript-era.md) | Era 4: TypeScript/React plantangenet monorepo (Jul–Aug 2026): portal/viewer, kinds, casting, TOPU | 
| [`06-concept-migration-matrix.md`](06-concept-migration-matrix.md) | Which concepts survived and where they live now (janet, fabric-domain, archives) |
| [`07-open-questions.md`](07-open-questions.md) | Unresolved ambiguities and open questions across the lineage |

The forward plan lives in the standard plans format:
[`plans/PLAN-pmp-janet-conformance-and-witness.md`](../../plans/PLAN-pmp-janet-conformance-and-witness.md)
— whether the Phase Manifest Protocol matches the frozen interface Janet now
satisfies, and the disposable Terraka distribution witness.

Related archives referenced throughout (read-only):

- `/home/srussell/Development/old/planter` — Jul 2026 coordination plane (micro_planter + mcp + sdk)
- `/home/srussell/Development/old/plantangenet` — Jul–Aug 2026 TS/React monorepo (portal/viewer, kinds, casting)
- `/mnt/archive/backups/cleanup/planter` — Mar–Apr 2026 bundle packager
- `/mnt/archive/backups/cleanup/big-planter` — Jun–Jul 2026 monolith
- `/mnt/archive/backups/cleanup/old-plant/plantangenet`, `rebuild`, `intermediary-plantangenet`, `save-plantan`, `plantangenet` (client) — workspace lineage snapshots

Current home of the surviving coordination plane:

- `~/src/janet/crates/micro_planter` — current micro_planter crate
- `~/src/janet/docs/planter/` — current planter docs
- `~/src/fabric/lib/domain/` — viewer/CLI/operator tooling (fabric-domain)

---

## One-line lineage

```
Mar 2026 bundle packager "planter" ──► plant_bundle crate (engine/bundle)
Jul 2026 old/planter (coordination: micro_planter + mcp + sdk)
        ▲
        └── built from the big-planter monolith (rebuild of Plantangenet crates)
                ▲
                └── plantangenet workspace lineage: monorepo → 8-repo split → rebuild/
Janet: crates/micro_planter (servicing phase etc.)
        └── old/planter/plantangenet TS UI era → viewer split to fabric-domain
```