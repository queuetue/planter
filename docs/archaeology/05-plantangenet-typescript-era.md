# Era 4 — plantangenet TypeScript Era (portal/viewer, kinds, casting)

**Period:** 2026-07-16 → 2026-08-17
**Location:** `/home/srussell/Development/old/plantangenet`
**Status:** Superseded. Viewer/operator tooling moved to `fabric-domain`; the
`simulation.*` / `net.plantange` authoring idiom and kinds model persisted into
janet. Earlier related UI: `cleanup/plantangenet` (greeter Vite app) and
`save-plantan` (discarded UI experiment).

## Identity

- npm/Turbo TypeScript monorepo ("A React-based monorepo for Planter
  coordination and Janet viewers"), 9 commits on `main`.
- Git: `818e52e` "feat: initial commit" (Jul 16) → `e1332fc` "stick people
  rule" (Aug 17).
- `docs/MANDATE.md` links `../../planter/docs/atom-kinds.md` and
  `../../planter/docs/acl/*` — this tree sat adjacent to and linked into
  `old/planter`.

## UI architecture

- **apps/web**: canonical workspace app. Started as the two-mode Portal/Janet
  SPA, then commit `8a2cfe4` "casting" (Aug 16) deleted the bridge client and
  repurposed it into the **casting-audition SPA** (`/brief /audition /callbacks
  /cast`, TOPU mock, React-three GltfViewer/SkeletonViewer) talking to Janet Web
  `/mcp` (two-API pattern: `casting.getStatus` + `narrative.present`).
- **legacy/**: a vendored copy of the pre-casting **unified portal SPA**
  (PortalMode + JanetMode, AtomViewer, IdentitySwitcher Cmd+K, OnboardingPanel)
  plus an **Express backend** with MCP proxy (`/api/mcp/:janetId/*`), LangChain
  chat agent, Janet REST wrappers. This is what the Docker image actually runs.
- **packages/ui**: shadcn-style `@workspace/ui` with retro 8-bit theme family.
- **precursors**: `cleanup/plantangenet` = Vite "Greeter" app (join a session as
  a tetrapod entity) using `@planter/connector` + `@planter/presentation`;
  `save-plantan` = discarded UI iteration (avatars, ACL, shad).

## The kinds model

Each `kinds/<name>/` dir: `spec.json` (authored-spec JSON Schema,
`https://core.plantange.net/schemas/...`), `runtime.json` (compiled state
schema), `*.js` (React renderer/lens), `index.mdx` (doc page with Managed
field annotations), `examples/*.yml`.

| kind | highlights |
|------|-----------|
| identity | `genome`, `subscribed_mandates`, citizenship (birth incorporation), subscriptions, role_requests |
| session | owner_identity derived owner>creator>genome; policy.writable_by; normalization steps |
| mandate | 8 mandate types, status/priority, workload_id (SPIFFE), subscribers, consensus; immutable from user-space |
| region | architecture, surface (field_2d), climate/soil/hydrology, subdivisions, features/natives by genome |
| area | building units/layers/spaces, region_id |
| creature | genome_id + creature {margins, drives, dissonance} |
| item / quest / law | economy / story-yaml (obtain/craft/deliver/explore) / engineered revocation cost |
| game | defs (lattice/matcher/kinematic_body), control, interactions; KNAT brand runtime surface; pong/naughts examples |
| rig | kind-adaptation mapping: subject + services + bindings (bound/unresolved/intentionally_unbound/deferred) |
| jazz | ensemble, form_length, vm_floor, cam_shape |

No consumer of the kinds tree was wired in this snapshot — it is a
schema/design artifact for a future kind-database/renderer bus.

## TOPU / consent / consensus / mandate docs

- **docs/TOPU.md** (507 lines): "Trust On Provisioning Use" — claim vs
  controller continuity vs identity vs authority; passkeys prove continuity,
  never truth; **authority flows from mandates, not from claims**. Entities:
  claimant, controller, credential, claim (append-only), identity, session,
  provisioning_lease, restriction, recovery; "the Yule Brenner case";
  hotel-metaphor bouncer.
- **docs/CONSENT.md**: census participation; roles via mandate_role_directory
  with field-level ownership (identity writes `requested`, workload writes
  `granted`).
- **docs/CONSENSUS.md**: consensus atoms + ACL derived from mandate.
- **docs/MANDATE.md** (702 lines): mandate system + long "Voob" section;
  "Mandates are accountability, not control."
- These are **evolutions, not copies** of old/planter docs.

## Casting

- **Casting** (Aug 16) is a theatrical-audition state machine for candidate
  judgment in a companion `~/src/casting-call` (FastAPI) system: phases
  PREPARATION → AUDITION → PRESENTATION → JUDGMENT; actions Release / Hold /
  Callback (HOLD vs CALLBACK "semantic, not structural"). ~2,014 lines of
  CASTING-*.md docs plus EXPLORATION-SUMMARY / PHASE-II-SUMMARY (99 tests;
  discovered the two-API MCP pattern).

## Bridge / legacy app

- `legacy/src/bridge/` wraps `@planter/bridge-sdk` (generated TS SDK). The
  symlink `legacy/node_modules/@planter/bridge-sdk` → `../../../planter/sdk/ts`
  is **broken** (no `plantangenet/planter/` dir); the real SDK lives at
  `old/planter/sdk/ts` and is exactly what this tree consumes. SPDIFF/JWT-SVID
  pasted manually (browsers can't reach SPIRE Workload API); default URL
  `ws://127.0.0.1:18097/bridge/ws`.

## What survived / was reorganized

- Portal + Janet viewer pattern → split out of janet to `fabric-domain`
  (`~/src/fabric/lib/domain/`).
- `simulation.*` authoring schema / `net.plantange` / `plantangenet.identity`
  naming persisted into current janet (identity.py, specs, mukalo/maatu).
- Casting-call concept moved into `fabrics/fabrics/casting-call/`.
- MCP proxy + agent pattern → replaced by MCP servers in `fabrics`.
- Linear: `old/planter` (Jul 12) → `plantangenet` (Jul 16) → janet + fabric
  (Aug+).

## Notable quotes

- TOPU: "The system never trusts the shape of the data." / "A claim that
  resembles an identity is still a claim."
- Voob: "ID = access. No games." / "Mandates are for the players; I am the
  bridge."
- Hardening: "Functional is when a valid operation succeeds; complete is when
  an attack produces bounded, observable response."
- Casting: "The distinction is semantic (what the judge was thinking), not
  structural."