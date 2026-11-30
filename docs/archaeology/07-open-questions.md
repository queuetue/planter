# Open Questions Across the Lineage

These are the ambiguities surfaced during cataloging. They are the natural next
investigation targets.

## Bundle-era

1. **Two different `plant_bundle`s.** The 8-repo `engine/bundle` (edition 2024,
   sha2) is byte-identical to `rebuild/redacted/bundle` and matches the bundle
   packager's exported type list exactly; `big-planter/source/bundle`
   (edition 2021, uuid, `DefaultHasher`) is a different parallel
   reimplementation. Which is the "official" destination of the March packager?
2. **Why did `ManifestBundleSections` typed lanes collapse back** to
   `BundleContentSections` in the successor, and was the genome-index/manifest
   machinery dropped with it? No doc explains.
3. **Which repo is the authoritative post-move home?** `rebuild/redacted/bundle`
   (file mtime 2026-04-10 07:38) vs `intermediary-plantangenet/engine/bundle`
   (initial import 2026-06-12) — both identical; origin copy unproven.
4. **No tags/remotes**: intended remote `git@github.com:queuetue/planter.git`
   not verifiable from snapshots.

## Workspace reorganization

5. **old-plant → 8-repo split has no explicit "split" commit** — only inferred
   via the AGENTS.md wording that the unified workspace "predates the split".
6. **Does big-planter predate or descend from the 8-repo set?** Its files start
   Jun 20; the 8-repo split config is Jun 13. Both coexist in docs as parallel
   checkouts of the same upstream content; the causal order is unresolved.
   Best model today: 8-repo split (unified/multi-repo) came first; big-planter
   is a parallel "flat rebuild" branch that became the monolith referenced by
   old/planter.
7. **`cleanup/plantangenet/client` is just a greeter leftover**, with broken
   `@planter/connector` / `@planter/presentation` symlinks — contents of those
   SDK packages are lost.
8. **`save-plantan`** was emptied; its ACL/mandates/shad prototype reappears in
   the TS plantangenet monorepo, but there is no explicit migration record.

## Coordination-plane / big-planter

9. **micro_planter authorship direction.** old/planter says it "was developed
   inside Janet's crates and extracted here," yet janet's import commit is
   dated Jul 12 09:16 and old/planter's Initial Import is Jul 12 17:59. Both
   claim downstream origin; the near-identical diff suggests same-origin
   maintained side-by-side. Which was the first home?

   Verified import commits (2026-07-12, both Scott Russell, same day):
   - Janet `c01fd11` "coordinator import" **09:16:38 -0400** —
     `crates/micro_planter/` first appears (bridge/mod.rs 232, protocol.rs 80,
     frame/clock.rs, policy/dust.rs, storage/{memory,sqlite}.rs; 3,395 lines).
   - old/planter `706981f` "Initial Import" **17:59:12 -0400** — full workspace
     (.agents, docs/memories, crates, mcp, sdk; +62,666 / −4,844 lines).
   Direction of authorship remains unresolved: Janet's timestamp is earlier by
   ~8.7 hours, and Janet's `micro_planter/src` is the file-identical superset
   that later gained the servicing phase, yet old/planter's README asserts the
   crates were "developed inside Janet's crates and extracted here." Both
   readings — Janet-first with old/planter as the published extraction, or
   same-origin side-by-side maintenance — fit the diffs.
10. **In-atom ACL migration never finished?** `PERMISSIONS-IN-ATOM-METADATA.md`
    lists three remaining tasks; `role_directory.rs` was deleted and consensus
    demoted. Did janet carry it forward or treat it as a checkpoint?
11. **Where did `casbin` actually get used?** Enforcer doc claims "not using
    the Casbin crate" while `casbin` is a dependency.
12. **Zavod (legitimization) integration.** Philosophically complementary to
    producer mandates but "not wired" — was it ever integrated?
13. **TOPU vs SPIFFE reconciliation.** Which became the production actor model?
    The 47-op TOPU surface is large relative to SPIFFE's presence.
14. **Was the embedded MCP ever retired?** In big-planter the bridge-only plan
    was marked "unstarted" while the Python MCP server and systemd deployment
    were built; `mcp.rs`/`PlanterMcp` was never deleted. Abandoned or partial?
15. **Servicing-phase boundary.** Janet added a whole Servicing phase +
    servicers + budgets after extraction; is that a reinterpretation of the
    planter-owned frame contract or a drift?
16. **OIDC/ZITADEL reality.** Docs claim OIDC support; dev env shows Zitadel
    unreachable and dev-token only. How did auth operate day-to-day?

## TypeScript-era

17. **kinds tree has no consumer** in the snapshot — was it meant for a future
    kind-database / renderer bus, or for Janet's KNAT surface?
18. **Bridge SDK symlink broken** (`plantangenet/planter/sdk/ts` doesn't
    exist); the real SDK is `old/planter/sdk/ts`. Was a copy expected at
    deploy?
19. **Why did apps/web pivot from portal to casting** while legacy/ kept the
    portal? Intentional product split or dead-end branch?
20. **`MANDATES.md` referenced from CONSENSUS/CONSENT does not exist** (file is
    `MANDATE.md`) — inherited-docs artifact.

## General

21. **"planter" name reuse** (packager / monolith / coordination plane) is
    deliberate but often conflated in docs; catalog uses era-qualified names to
    disambiguate.
22. **`~/src/planter` is a 0-commit bare git right now** — this catalog is its
    first content, and the standing home of the coordination plane remains
    `~/src/janet/crates/micro_planter` until a decision is made.