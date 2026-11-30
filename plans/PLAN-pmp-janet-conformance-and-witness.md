# PLAN: PMP and the frozen interface Janet satisfies

**Use plain ascii in this document only.**

Status:
- Draft for review on branch `review/archaeology-catalog`.
- Catalog and interface pins preserved in `docs/archaeology/`.

Companion documents:
- `docs/archaeology/ARCHAEOLOGY-INDEX.md` - the historic visions catalog.
- `docs/archaeology/03-big-planter-monolith.md` - the big-planter lineage.
- `docs/archaeology/04-coordination-plane-extraction.md` - micro_planter lineage.
- `docs/archaeology/07-open-questions.md` - the unresolved Big Planter ->
  Micro Planter authorship direction and two 2026-07-12 imports.

Goal:
Prove whether the old Phase Manifest Protocol (PMP), as built in this
repository, can be tested end-to-end against the frozen interface Janet now
satisfies, and recommend one of three implementation routes with evidence:
revive the old executor, reuse its protocol with a thin adapter, or carry the
useful ideas into a new implementation. Janet's world authority and frame
clock stay behind their existing boundary.

Motivation:
"planter" names several different systems. This repository is the PMP
executor (2025); Janet's `micro_planter` is the modern executor that absorbed
the coordination-plane ideas. The catalog records the lineage but does not yet
show whether PMP requests and receipts can be matched to Janet's frozen bridge
surface. A short, low-risk probe can establish that relationship before any
merge, image, or tag.

Constraints:
- Janet's world authority (`src/janet/world_servicing.py`,
  `WorldServicingAuthority`) and frame clock (`crates/micro_planter/src/frame/`)
  are not modified by any phase of this plan.
- No new infrastructure unless a repeated operational problem justifies it.
- One disposable Terraka run is the proposed distribution witness.
- The real Silver/Wootz comparison keeps the current runner; record inputs,
  host load, resource limits, exit or suspension status, and artifact hashes.
- Use Mini as the constrained-host evidence.
- Silver specimen capture and Wootz work proceed independently.
- Plain ascii only, matching the host repos' plan format.

Non-Goals:
- Merging to main, publishing an image, or tagging in this plan.
- Modifying Janet internals.
- Building a second clock, store, or world authority.
- Starting the 2,880-frame overnight bake (requires explicit authorization).

---

## Current State

Audit of existing implementation and context.

Already Done:

- Upstream `queuetue/planter` fetched to sibling checkout
  `/home/srussell/src/planter-upstream`; head confirmed
  `29b0dc24764faa3f6d8828580c258992ec0e554a` (`main`, 2025-07-20).
- Review branch `review/archaeology-catalog` branches from that head.
- Archaeology catalog imported as `docs/archaeology/` (index + 7 notes +
  this plan), root README retains the upstream executable content with a
  link to the catalog.
- Interface A pin: PMP protocol doc `PROTOCOL.md` v1.0.0 draft,
  `application/vnd.phase-manifest+json`, protocol id `phase-manifest-pmp`.
- Interface B pin: Janet frozen interface at
  `d507bac56e866165db2936e6415e8cfdb22b97ee` (HEAD = Silver pin);
  bridge spec `src/planter/spec/bridge.protocol.md` + `bridge.schema.json`.
- The two 2026-07-12 imports verified: Janet `c01fd11` "coordinator import"
  09:16:38 and old/planter `706981f` "Initial Import" 17:59:12; authorship
  direction remains unresolved and is preserved in the catalog.

---

## Proposed Approach

Test the relationship between two interfaces via a thin edge probe, then
recommend one route. Phase I builds the probe as a wire translator that turns
PMP-shaped requests into the Janet bridge `ClientMessage` /
`ServerMessage` pairs at pin `d507bac`, without touching Janet internals.
Phase II runs the disposable Terraka distribution witness on Ruoff with a
coordinator launch/observe/collect sequence. Phase III compares Silver and
Wootz using the current runner plus recorded metrics and hashes, with Mini
as the constrained-host evidence. Phase IV closes the loop by recommending
one of the three routes with the evidence gathered.

---

## Phases

### I - Conformance probe: PMP emulation over the frozen Janet bridge

Status: Unstarted

Problem
Whether PMP launch / retry / status / cancel / result paths have direct
counterparts in the Janet bridge surface, and whether a thin adapter can
carry them without changing Janet.

Approach
Implement a small client-side translator (stdio or lone `ws` client, not a
server) that:
- reads a PMP manifest (`Post /plan` shape);
- maps each phase to `BindToMandate` + `SnapshotPut` + `ClockStep` /
  `StepAt` calls on the bridge;
- maps status requests to `ClockStatus` / `FrameState` / `FrameServices` /
  `DustStatus`;
- maps cancel to `ClockPause` / `ClockResume`;
- maps result to `SnapshotGetHead` / `SnapshotGetObject` receipts.

Deliverables
- `tools/pmp_probe.py` (or inline script) with a pinned manifest fixture.
- A request/receipt trace table matching PMP fields to `ClientMessage` /
  `ServerMessage`.

Tests
- Run against the loopback host bridge (`LOOPBACK-HOST.md`,
  `bin/main.rs`) at `d507bac`.
- Assert each PMP request yields the corresponding frozen `ServerMessage`.
- Known-good callers to lean on: `crates/micro_planter/test_bindings.py`
  (PyO3 `PyFrameManager.step`), `tests/test_planter_roundtrip.py`,
  `tests/test_coordination_bridge.py`, `tests/test_bridge_ask.py`.

Done When
- [ ] All mapped request/receipt pairs return green over the bridge at
      `d507bac`.
- [ ] No Janet source changed; world authority and frame clock untouched.
- [ ] Evidence recorded in `docs/archaeology/compat-evidence/`.

#### I.a

Risks: PMP `retry.max_attempts` has no 1:1 bridge message; Janet achieves
idempotency via op receipts and kind-servicer replay. The probe must
document where retry is a client-side policy over `SnapshotRestore`, not a
server message.

#### I.b

Risks: PMP `Post /apply` is unimplemented in the old executor
(`routes/apply.rs` returns a placeholder). The probe emulates the intended
Apply semantics (commit staged plan) via `SnapshotRestore` and does not
claim the old server path is functional.

---

### II - Distribution witness: one disposable Terraka run on Ruoff

Status: Unstarted

Problem
Demonstrate that a coordinator can launch a pinned workload, observe it
through the existing surface, and collect its terminal artifacts, without new
infrastructure.

Approach
Use a single disposable Terraka bake as the witness. Pins: Janet
`d507bac56e866165db2936e6415e8cfdb22b97ee`, Fabrics `2aaece5` (Terraka F.5.b),
Lotor current local head; workload = `terraka.hosted_household` with a
bounded target frame slice and the established budget ceilings
(store <= target, min-free 2 GiB, RSS <= 250 MB, host MemAvailable >= 96 MiB).

Coordinator sequence on Ruoff (host with a Forgejo runner and `/tank`
capacity):
1. Launch: register the world with Janet at pinned revisions, start the bake
   via Lotor `BakeSpec`; no new tool.
2. Observe: `lotor_bake_status` lifecycle (`pending` -> `running` ->
   `completed | suspended | stopped | failed`) plus durable 60 s samples.
3. Collect: checkpoint DB, `MANIFEST.txt`, `SHA256SUMS`, `storage-analysis.json`
   under a dated path with the exact input pins; record inputs, host load,
   resource limits, exit-or-suspension status, and artifact hashes.

Deliverables
- A dated witness receipt under `docs/archaeology/witness/` in the catalog.

Tests
- The bake either completes, suspends, or terminates with a recorded reason.
- Artifacts and hashes are preserved; no Janet source changed.

Done When
- [ ] One disposable Terraka run launched, observed, and collected on Ruoff.
- [ ] All witness fields (inputs, host load, limits, status, hashes) recorded.
- [ ] Mini constrained-host evidence optionally recorded for comparison.

---

### III - Silver vs Wootz comparison (current runner)

Status: Unstarted

Problem
Compare the pinned Silver specimen capture and the Wootz work without a
second implementation.

Approach
Keep the current runner. Record, for each side:
- inputs: exact revisions (Janet Silver `d507bac`, Fabric Silver
  `e13d34f8efbe6ece095174158604889ac018f1f1`, Fabrics/Lotor pins);
- host load: RSS, CPU, MemAvailable samples;
- resource limits: assigned budgets/ceilings;
- exit or suspension status: lifecycle outcomes;
- artifact hashes: `SHA256SUMS` over every produced artifact.

Use Mini for constrained-host evidence (limited free disk and memory) and
Ruoff for the flexible-host witness.

Deliverables
- A comparison table in the catalog (accepted into
  `docs/archaeology/06-concept-migration-matrix.md` or a new notes page).

Tests
- No new runner, store, or clock introduced.
- Both Silver and Wootz proceed independently of this plan.

Done When
- [ ] Silver specimen capture and Wootz trees remain untouched and unpushed.
- [ ] Comparison metrics and hashes recorded with exact pins.

---

### IV - Route recommendation

Status: Unstarted

Problem
Choose one of the three routes with evidence gathered in Phases I-III.

Approach
Evaluate:
1. Revive the old executor: rejected on current evidence - `driver::execute`
   runs a stub (`python3 -c "print('Executing phase')"`), `Post /apply` is
   unimplemented, and running it duplicates Janet's world authority.
2. Reuse its protocol with a thin adapter: expected to pass Phase I; the
   bridge pairs cover status/cancel/result, and launch maps to
   `BindToMandate` + `ClockStep`/`StepAt`.
3. Carry the useful ideas into a new implementation: fallback if Phase I
   exposes a gap the adapter cannot bridge.

Deliverables
- Decision recorded in the Decision Log below with the Phase I-III evidence.

Tests
- Recommendation is internally consistent with the Phase I-III results.

Done When
- [ ] One route recommended; reasons cite Phase I-III evidence.
- [ ] Janet boundary preserved in the chosen route.

---

## Alternatives Considered

- Keeping the plan only as prose without an executable probe. Rejected: the
  request/receipt matching would remain untested.
- Building a full PMP server shim in front of Janet. Rejected: heavier than
  the thin-adapter probe and invites a second authority.
- Folding the witness into the existing overnight bake. Rejected: the
  2,880-frame bake requires explicit authorization; a bounded disposable run
  is the review-safe witness.

---

## Decision Log

| Date | Decision | Reason |

---

## Additional Context

- PMP HTTP surface: `Post /plan`, `Post /apply`, `Post /manifest`,
  `Get /state`, `Get /diff`, `Get /logs`, `Get /phases/:id`, health,
  `/STOP`, `/RELOAD`; NATS `plan.session.<id>.*` subjects.
- Janet bridge wire contract: WebSocket `/bridge/ws`, port `18097`, UTF-8
  JSON text frames, `type` discriminator, `snake_case`.
- Ecosystem capability matrix (Lotor `PLAN-MCP-authority-surfaces`) shows
  world servicing execution is Janet authority, Lotor trigger; bake
  commission/pause/stop/recover remains missing (`M`).
- Constrained host facts used for witness sizing:
  `/home/srussell/terraka-bake-archaeology/` (specimens 20/144/1008 frames,
  `SHA256SUMS`); W2 measured 864 frames = ~12,501 allocated DB bytes/frame
  and ~11.11 `kind_servicing` rows/frame.

---

## Additional Cross Project Requirements (optional)

### Build Alignment

- Probe may import only artifacts built from janet at `d507bac`; no new
  cross-repo dependency.

### Versioning

- Witness and evidence record exact pins; artifact identity is revision
  identity.

### Documentation

- Catalog and this plan live in `docs/archaeology/` and `plans/` on the
  review branch; root README keeps its upstream executable content.

---

## Effort Summary and Progress

- Unstarted [ ]
- In Progress [-]
- Deferred [+]
- Complete [x]

| === | Phase | Effort | Notes |
| --- | --- | --- | --- |
| [ ] | I | low | Conformance probe |
| [ ] | II | medium | Disposable Terraka witness on Ruoff |
| [ ] | III | low | Silver vs Wootz comparison |
| [ ] | IV | low | Route recommendation |

---

## Technical Debt

- Old executor route is blocked by stub driver and unimplemented apply.
- Lotor bake commission/pause/stop/recover capability is `M` (missing);
  the witness uses the existing `lotor_bake_status` only, which is read-only.
- Director clock seek (`Clock*`/`Epoch*`) semantics exist but the probe must
  confirm `StepAt` availability on the loopback host.