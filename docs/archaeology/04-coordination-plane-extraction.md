# Era 3 — Coordination-Plane Extraction

**Period:** 2026-07-12 → 2026-07-19
**Location:** `/home/srussell/Development/old/planter`
**Status:** Immediate ancestor of the current `micro_planter` vendored in
`~/src/janet/crates/micro_planter`.

## Identity

- README: *"Planter is a rebuild of `~/src/big-planter` as a distributed
  system. The coordination core, `micro_planter`, was developed inside Janet's
  crates and extracted here."*
- Git: 22 linear commits (Jul 12 "Initial Import" → Jul 19 "versioned atoms"),
  author Scott Russell, no branches/tags/remotes. +62,666 / −4,844 lines.
- Concept phases (commit clusters):
  1. SDK baselines → 2. SPIFFE/auth → 3. Mandates + Zavod → 4. Identity/session/
     binding → 5. ACL Phase 1 (identity) & 1.5 (mandate) + citizenship → 6.
     registry/subscriptions → 7. Clock/frame/epochs → 8. ACL redesign (Casbin
     enforcer) → 9. Security ALPHA + subscriptions-as-atoms → 10. Hardening II
     (fuzz/loom/chaos/toxiproxy) → 11. Consensus enforcement → 12. Permissions/
     atom-kinds → 13. Auth MCP / TOPU → 14. mandate_service → 15. in-atom ACL
     (`_permissions`/`_created_by`, role_directory removed) → 16. Versioned
     atoms (`_versions` git-on-atom snapshots).

## Architecture

Workspace `crates/*`: `micro_planter` (coordination core, ~16k LOC) +
`legitimization` (Zavod) + `mcp/` + `sdk/` (9 languages).

### micro_planter modules

| Module | Notes |
|--------|-------|
| `storage/` | `StorageBackend`, `MemoryKvStore`, `SqliteKvStore`, `HotCache` |
| `policy/` | `DustEnvelope/DustStrategy` (get=1, delete=2, put=3, list=max(10,n)), `Mandate` (813 lines), `MandateService` (frame service) |
| `frame/` | `FrameManager::step` = tick → init → active → cleanup → flush; `Clock` (atomic frame, epoch, interval, seek) |
| `bridge/` | WebSocket gateway (4604 lines), protocol (83 client / 27 server variants; TOPU 47), auth, binding, birth_incorporation, registry, topu, tests |
| `acl/` | Casbin-inspired enforcer (`isOwner`, `keyMatch2`), policy.csv tiers, dynamic consensus policies |
| top-level | `ecosystem.rs` (Salmon Run hooks: bear/scavenger/spawner/filter_feeder), `error.rs`, `pymodule.rs`, `bin/main.rs` |

Deps: axum, tokio, sqlx, casbin, spiffe (opt), pyo3 (opt), sha2, chrono, uuid,
parking_lot. Dev: proptest, loom, tokio-tungstenite. Plus `fuzz/` (2 targets)
and `tests/{chaos,concurrent_frame}.rs`.

### Zavod (crates/legitimization)

- *Operational legitimacy substrate* whose authority derives from continuous,
  auditable operation rather than mandate, growth, or ideology.
- Three planes: Operational (factory), Metabolic (Apollo), Homeostatic (Granary);
  ContinuitySignal / CDS; GFFS_1–7; regime types X1–X6.
- Complementary to (not wired into) the mandate/consent loop.

## Governance story

- **Two authentication planes into one ACL** (AUTHENTICATION.md): SPIFFE
  workload identity + TOPU ("Trust On Provisioning Use") pseudo-controllers.
- **ACL**: deny-by-default PERM model on virtual authz path
  `/{actor}/atoms/{kind}/{id}`; tiers: `planter` full, `public/anonymous` read
  on discovery atoms, `simulation*` open, identity/mandate/subscription/
  consensus public read; dynamic consensus policies from `mandate.consensus`.
- ACL evolution is the repo's spine: Phase 1 → 1.5 → redesigned → in-atom
  `_permissions`. Core principle: *"Systems cannot own their own authority.
  They can only read it."*
- **Consensus**: views at `atoms/consensus/{group}:{member}:{subject}`, member
  writes own slot only, public read/list/subscribe.
- **Mandates** (docs/MANDATE.md): Janet=Producer (distributes dust), Portal=
  Client (consents), Voob=bridge participant (*"I am the bridge"*);
  priority hierarchy with Survival (M0) prior to priority.

## MCP / SDK

- `mcp/planter_mcp`: Python stdio MCP server proxying the bridge
  (`ws://localhost:18097/bridge/ws`); grew from 17 `planter_*` tools to ~50+
  (incl. full TOPU family, epoch, janet_ask).
- `sdk/`: generated polyglot SDKs (TS, Python, Rust, Go, C, Lua, Swift, Kotlin,
  Godot 4) from `sdk/spec/bridge.protocol.md` + `bridge.schema.json` via
  codegen — a contract-first story.

## Plans / skills

- Security hardening phases I–IV (subscription ACL, fuzzing, concurrency, chaos),
  subscriptions / subscriptions-as-atoms, atom-version snapshots.
- `.agents/`: planter agent `domain.md` (temp 0.1), skills bridge-protocol /
  frame-coordination / policy-dust / storage-tiers / connect-runner /
  diagnose-runner / planter-mcp / planter-rag (+ deferred live-state-bridge).

## Delta vs current Janet micro_planter

Added in janet later:
- `frame/servicing.rs` — new **Servicing** phase (Idle→…→Servicing→Active→…)
  with phase barrier.
- `frame/budget.rs` — idempotent dust accounting (`ServicingAccount/Budget/
  Outcome`), conservation.
- `frame/kind_servicer.rs` (1637), `memory_servicer.rs`, `obligation_servicer.rs`,
  `election.rs` — certified-kind / Membry / contest-upkeep / election harnesses.
- Proto: `SpatialFramePut {frame, rows}` / `SpatialFrameAccepted`
  (post-physics pre-frame spatial ingestion).
- **Storage moved** to `janet_atom::storage` (memory.rs/sqlite.rs deleted here;
  `storage/mod.rs` is a 10-line re-export shim).
- `bin/main.rs` → **loopback-only** dev host (transient memory store).
- pymodule.rs expanded (116→1206).

Removed/renamed in janet docs: dropped empty `docs/concepts/`, added
LOOPBACK-HOST.md, FRAME-PHASES.md, PLANTER_TIME_SCHEDULING.md,
ATOM-SNAPSHOT-VERSIONING.md, AC_CAUSAL_PERMISSION.md.

## Notable quotes

- "Planter manufactures time. … Not approximate. Exact. Linear. No drift."
- "Systems cannot own their own authority. They can only read it."
- "Denied operations cost 0 dust" (anti-DoS).
- "The blob IS the representation … cheap, honest, farmer-grade storage."
- "All of this can be emulated via spiffe actor and acl hooks on atoms."
- "Refill dust at frame boundaries, never mid-frame. Hooks never block the hot
  path."
- Golden rule: if a coordination need requires a Janet domain crate, **stop and
  report back** — never pull domain crates into micro_planter.

## Open questions

- Was the in-atom ACL migration (`aa8005f`) ever finished? (CONSENSUS demoted,
  role_directory deleted, migration left mid-flight.)
- Where did the `casbin` crate actually get used (enforcer claims "not using
  the Casbin crate")?
- What happened to Zavod after this repo?
- Which auth plane (TOPU vs SPIFFE) became the production actor model?
- The servicing phase design is a Janet-side evolution — does it weaken the
  "planter owns the frame" boundary or reinterpret it?