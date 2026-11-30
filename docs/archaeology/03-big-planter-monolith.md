# Era 2 — The big-planter Monolith

**Period:** 2026-06-20 → 2026-07-11
**Location:** `/mnt/archive/backups/cleanup/big-planter`
**Status:** Superseded. The architectural DNA flows into the coordination plane
(Era 3) and janet.

## Identity

- The `~/src/planter` monorepo at its "big-planter" stage: the Plantangenet
  simulation engine rebuilt crate-by-crate.
- Git: 30–31 commits, `main` + `test-runner` branch, no remotes preserved.
- Self-description (AGENTS.md): *"Fresh Cargo workspace for the Plantangenet
  simulation engine — rebuilt crate-by-crate."*
- Final commit `2989945` "wip" (2026-07-11); then the tree went quiet and the
  distributed rebuild was formalized (`.opencode/.retired/{janet,plant}.md`
  show the Janet/Planter agent split).

## Architecture

- Workspace of ~30 `plant_*` crates (plus waldo/greeter/presentation/connector/
  planter-mcp/knat), `source/` layout, no single uniform workspace (AGENTS
  claims "No root workspace" while a 28-member root Cargo.toml exists — a known
  doc/code drift).
- Core chain:

```
plant_atom   (identity, genome, entropy, KvStore: Memory/Cached/Snapshot, cohorts, dynamics)
plant_frame  (FramePhase Idle→BeginningFrame→Servicing→Active→Aggregation→EndingFrame,
              ForgeService, FrameState/dust, HookContext, CohortScheduler)
plant_forge  (ForgeGraph: Anchor/Generator/Field/Institution nodes +
              Constraint/Produces/Feeds/Governs/Interacts edges,
              compile_forge, ForgeKindHandler, KindRegistry, ProvenanceLog, DirtySet)
plant_runner (FrameManager, HookDispatcher, clock, HTTP/SSE, embedded MCP 21→28→39 tools,
              snapshot, players, skills, spec loader, describe)
knat-core    (live typed control graph surface)
+ domain crates: creature (212 tests), music (60+ rs), voice, jazz, pop, area,
  region, location, contest, hob, vrooom, rezz, resources, vegetation, scenario…
```

## The Bridge / MCP / KNAT story (the connective thread)

Three-phase evolution visible in docs:

1. **Embedded MCP only** — runner embeds PlanterMcp via rmcp (`--mcp` stdio and
   `POST /mcp`); opencode connects as local subprocess; "ask @JanetAgent".
2. **Two-interface consolidation** — `plans/bridge-authentication-and-connector.md`:
   local MCP (no auth) + remote authenticated KNAT bridge
   (`source/runner/src/bridge/{mod,auth,gateway,knat_mapping,whitelist}.rs`,
   `auth.rs` BridgeGuard, `@planter/connector` TS library).
3. **Bridge-only runner** — `plans/PLAN-bridge-only-interface.md` (2026-06-26):
   retire the embedded MCP; runner's sole interface is the authenticated KNAT
   bridge; a **standalone Python MCP server** (`source/planter-mcp`) is the
   bridge client. *"The runner knows only the bridge protocol, all agent
   interaction goes through the authenticated bridge."* This Python MCP server
   (BridgeClient + MCP stdio + reconnect + local SQLite shadow store + 39 tools)
   materially exists and is deployed via systemd — this is the architectural
   DNA of the modern agent↔runner boundary.

Auth: dev-token + OIDC JWT (`BridgeAuthenticator`, `RUNNER_DEV_TOKEN`,
`RUNNER_OIDC_ISSUER`); Zitadel at `login.plantange.net` was unreachable from
dev; full authz-code flow deferred.

## Audio / music (flagship use-case)

- **Planter–Voob live music bridge** (BRIDGE_CONCEPT/SCHEMA/AGENT/README,
  UNIFIED_MUSIC_SCHEMA, JAZZ_POP_VOOB_BRIDGE): Planter *expectation snapshot*
  (tempo/beat grid/form/harmony/roles) vs Voob *observation snapshot*
  (room-listener & sound-quality audio analysis, ~1–3s latency) → alignment
  snapshots with confidence arbitration + latency correction.
- Three latency regimes: **Coach** (1–3s, soft human guidance),
  **Conductor** (100–500ms, adaptive response), **Clock** (<50ms, strict lock).
- Implementation: `source/runner/src/alignment/` (pure deterministic compare),
  `audio/` (CPAL capture, OSC output), `sensors/voob_observation_provider.rs`,
  `forge/services/music_bridge_service.rs`, `tools/bridge_service/*.py`.
- "Loose in the mechanical sense … but tight in the musical sense."

## Plans / memories inventory (one-liners)

- bridge-authentication-and-connector.md — two-interface consolidation + connector (I–III done)
- PLAN-bridge-only-interface.md — single bridge-only runner + Python MCP server (phases marked unstarted, code largely built)
- atom-as-kind-description.md / explain-pipeline.md — LLM atom description through kind lenses
- bauplan-describer / bauplan-domain / presentation-sdk / skills-over-mcp — description/interpretation as standalone MCP-speaking "lens/skill" processes
- creature / spec-loading-and-kind-registry / SCOPE-RECALIBRATION — generic spec-driven kind loading
- .serena/memories/planter/* — workspace memories, deployment, RAG, MCP progress, kind handlers
- .serena/memories/live-state-bridge/* — KNAT-native bridge design (transport-agnostic, frame-synchronized, agent debug-only)

## What was extracted / succeeded

1. The **bridge-only / standalone-MCP** architecture survived computation.
2. The **WebSocket bridge protocol shape** (auth → typed request/response,
   full-tool-surface messages) became the protocol the future micro_planter
   plane expected.
3. **Janet vs Plant agent personas** foreshadowed the Janet/Planter split.
4. **KNAT** as transport-agnostic control graph substrate.
5. The **six-crate core + domain crates** became independently-buildable units
   that were later carved further.
6. **Atom-describe / present-kind lens** architecture persisted.

## Notable quotes

- "Rebuilt crate-by-crate."
- "Do not encode names, labels, or properties into the uuid."
- "All entities (including players) are stored as atoms in a single KvStore."
- "KNAT does not define how messages move across the network. It defines the
  structure of the control graph once a connection exists."
- "The runner core knows nothing about tetrapods, regions, or items.
  Domain-specific interpretation is a skill."
- "a noisy microphone doesn't mean the musician is musically bad" — confidence
  gates audio judgments.

## Open questions

- Was the embedded MCP (mcp.rs) ever actually retired, or did the bridge-only
  plan stay mid-flight?
- OIDC/ZITADEL claims vs day-to-day dev auth — how did auth actually operate?
- The final commit went silent after 2026-07-11; extraction to the distributed
  plane is documented as a narrative, not as an in-tree commit.