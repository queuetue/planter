# Concept Migration Matrix

Which concepts appeared where, which carried them forward, and where they live
today. "First" = earliest directory in the surviving lineage; "Now" = current
location (janet or archives).

| Concept | First appeared | Carried through | Now |
|---------|----------------|-----------------|-----|
| atoms / KvStore | old-plant monorepo; big-planter `source/atom` (KvStore, MemoryKvStore) | micro_planter storage → janet_atom::storage | janet `crates/atom` (SQLite atoms.db, Spec/Chem/System) + `crates/micro_planter/src/storage` |
| frame / clock / dust | big-planter `source/frame` (FrameManager/Clock/Dust) | old/planter `crates/micro_planter/src/{frame,policy}` | janet `crates/micro_planter/src/frame` + `crates/clock`; docs/planter/clock_frame_* |
| servicing phase (init→servicing→active→cleanup) | janet evolution post-extraction | — | janet `crates/micro_planter/src/frame/servicing.rs` + budget/kind/memory/obligation servicers |
| forge / kinds | big-planter `source/forge` (KindRegistry, ForgeKindHandler); 8-repo `forge` submodule | kinds model in plantangenet TS; spec loading | janet: kind registry as content-in-downstream seam (no `forge` crate); `simulation.*` schema idiom persists |
| bridge / WebSocket | big-planter `source/runner` HTTP/SSE + BRIDGE_* docs; KNAT bridge gateway | old/planter `bridge/` (protocol, gateway, topu) | janet `crates/micro_planter/src/bridge` (protocol+gateway) |
| MCP | big-planter embedded PlanterMcp (28 tools) | old/planter `mcp/planter_mcp` (bridge client, ~50 tools) | janet `planter_tools`; fabric MCP servers; viewer via fabric-domain |
| mandates / ACL / TOPU / SPIFFE | big-planter auth docs; old/planter ACL enforcer + TOPU + mandate | plantangenet TS TOPU/CONSENT/CONSENSUS/MANDATE docs + topu.rs | janet `crates/mandate` + `crates/micro_planter/src/{acl,policy,bridge/topu.rs}` |
| dust policy | big-planter frame dust; old/planter PolicyStore + DustEnvelope | janet policy | janet `crates/micro_planter/src/policy` |
| salmon-run storage tiers (Live→Hot→Warm→Chem) | old/planter ecosystem hooks | janet | janet `docs/planter/memories/planter/salmon_run_pattern.md` + ecosystem.rs |
| bundles (.plant) | bundle packager "planter" crate (Mar–Apr 2026) | → plant_bundle (engine/bundle + redacted/bundle, identical); big-planter has a separate parallel plant_bundle | not in janet as a CLI; plant_bundle types in archives |
| audio / VOOB live-music bridge | big-planter (BRIDGE_*, PLANTER_AUDIO_ANALYSIS, DOWNBEAT_, JAZZ_POP_VOOB_BRIDGE) | 8-repo domains (jazz/music/voice); janet crates | janet `crates/janet-audio`, jazz/music/pop; voob remains doc-heavy |
| KNAT | 8-repo `knat` submodule; rebuild knat-core; big-planter source/knat | old/planter archived | not in janet as a crate; retained in archived trees |
| UI portal / viewer | greeter (cleanup/plantangenet client); waldo; save-plantan | plantangenet TS portal+viewer (legacy/) | janet viewer via fabric-domain (`~/src/fabric/lib/domain/`) |
| Zavod legitimization | old/planter crates/legitimization | janet crates/legitimization (verify) | janet crates/legitimization (verify) |
| Servicing/janet-specific governance (consensus, role directory, subscriptions-as-atoms) | old/planter (then removed/reduced in in-atom ACL rework) | janet docs | janet doc/plan provenance |

## Survivor snapshot (as of Nov 2026)

- **Coordination plane**: `~/src/janet/crates/micro_planter` (with servicing),
  `~/src/janet/docs/planter/`.
- **Viewer/operator**: `~/src/fabric/lib/domain/`.
- **Bundle**: `plant_bundle` types in archived engine trees.
- **Workspace home**: `~/src/planter` — intentionally empty (this catalog is
  the first content).