# PLAN: PMP and the frozen interface Janet satisfies

**Use plain ascii in this document only.**

Status:
- Deferred on branch `review/archaeology-catalog` as of 2026-11-30.
- Catalog and interface pins preserved in `docs/archaeology/`.

## Closeout and return to Janet/Lotor

The catalog import (`2b1959c`) and operator-trace revision (`f975579`)
preserve the investigation. The four phases below describe work we could
resume if an actual coordination need arises. They are deferred. The review
branch is the archival reference. Reserve a Planter `silver` tag for a
demonstrated Planter runtime baseline.

The next Terraka bake belongs to the existing Janet/Lotor effort. Preserve and
verify the terminal 634-frame Silver specimen before changing its host or
reusing its paths. For the next bake, use the existing runner, disposable state
and store paths, and the established resource guards. Capture the exact launch
command or configuration, revision and image pins, seed and frame bounds, host
load and limits, observed lifecycle and terminal reason, and the checkpoint and
artifact manifest with hashes. Lotor's read-only status supplies operator
observations. Janet owns world servicing and the frame clock. Use Mini for
constrained-host evidence and Ruoff for a controlled comparison when needed.

Keep the operator trace with the Janet/Lotor experiment evidence. It can later
inform Planter's workload declaration, dependency and retry policy, status and
artifact handoff. Reopen the Planter plan when a concrete recurring
coordination problem warrants that work. A successful bake through the current
runner is evidence for that runner. PMP conformance would require its own
witness. The Silver/Wootz comparison has its own schedule.

Companion documents:
- `docs/archaeology/ARCHAEOLOGY-INDEX.md` - the historic visions catalog.
- `docs/archaeology/03-big-planter-monolith.md` - the big-planter lineage.
- `docs/archaeology/04-coordination-plane-extraction.md` - micro_planter lineage.
- `docs/archaeology/07-open-questions.md` - the unresolved Big Planter ->
  Micro Planter authorship direction and two 2026-07-12 imports.

Goal:
Answer the first question with an operator trace, then compare the old Phase
Manifest Protocol (PMP), as built in this repository, against that observed
reality and recommend one of three routes with evidence: revive the old
executor, reuse its protocol behind the existing entry point, or carry the
useful ideas into a new implementation. Janet's world authority and frame
clock stay behind their existing boundary.

Motivation:
"planter" names several different systems. This repository is the PMP
executor (2025); Janet's `micro_planter` is the modern executor that absorbed
the coordination-plane ideas. The earlier draft mapped PMP launch/apply/cancel
onto bridge primitives (`BindToMandate` + `ClockStep`, `SnapshotRestore`,
`ClockPause`) - useful analogies but the wrong layer: pausing a clock does
not cancel a workload, and restoring a snapshot does not apply a deployment.
The first question is operational, not wire-level: what does a coordinator
need to know to launch, observe, and collect one Janet workload through the
existing Lotor or Job entry point? Use the Ruoff run to answer that, then
re-read PMP's manifest, dependency, and retry ideas with an actual operator
trace in hand.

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
- Review branch `review/archaeology-catalog` pushed to GitHub; commit
  `2b1959cf64b26fb8769620cb1beb7a5c9e83fde6` carries the catalog import and
  this plan.

Known operator entry points on the current system (Lotor side):

- World registered in `worlds.toml` (checked in) or the live
  `/root/lotor/worlds.toml`; each world binds a `surface_factory`,
  `setup_factory`, `service_factory`, and `service_world_id`.
- `BakeSpec` (lotor/src/world_servicing.py) bounds one servicing operation:
  `bake_id`, `target_frame`, `deadline_s`, `state_path`, `store_path`,
  `max_store_bytes`, `min_free_bytes`, `max_rss_kb`,
  `min_host_available_bytes`, `max_consecutive_failures`,
  `sample_interval_s`.
- Observation is read-only today: `lotor_bake_status` (operator MCP tool)
  returns lifecycle `pending | running | completed | stopped | failed |
  suspended`, current/start/target frame, failure reason, resource samples.
- Collection is manual and external: the W2 work preserved checkpoint DBs,
  `MANIFEST.txt`, `SHA256SUMS`, and `storage-analysis.json` under
  `/home/srussell/terraka-bake-archaeology/`.
- No operator tool exists yet to commission, pause, stop, or recover a bake;
  the capability is marked `M` (missing) in the Lotor MCP authority matrix.

---

## Proposed Approach

Do the operator trace first, then re-read PMP against it.

- Phase I launches one disposable Janet workload through the existing entry
  point and records exactly what the coordinator must know to launch, observe,
  and collect it. This is the evidence-gathering run (Ruoff), with the
  request/receipt pairs it actually exercises.
- Phase II re-reads PMP's manifest, dependency, and retry ideas against the
  Phase I trace, naming which ideas are already served by the Lotor/Janet
  surface and which are genuinely new.
- Phase III compares Silver and Wootz using the current runner plus recorded
  metrics and hashes, with Mini as the constrained-host evidence.
- Phase IV closes the loop by recommending one of the three routes with the
  evidence gathered.

The PMP->bridge mapping (`BindToMandate`, `SnapshotRestore`, `ClockPause`)
is deliberately not built first: the trace decides whether the useful layer
is the operator surface (Lotor bake / Job entry point) rather than
brick-layer bridge messages.

---

## Phases

### I - Operator trace: what must a coordinator know to launch, observe, and collect one Janet workload

Status: Deferred

Problem
Planter-level coordination is only meaningful if one Janet workload can be
launched, observed, and collected through the existing Lotor or Job entry
point. That question must be answered with real runs before PMP ideas are
mapped onto the system.

Approach
Run the disposable Terraka bake as the trace. Record, per the coordinator
contract:
- Launch: the exact inputs (world registration entry, `BakeSpec` fields,
  pinned revisions for Janet/Fabrics/Lotor, and the host where the bake
  attaches).
- Observe: the tool calls and receipts that report lifecycle, current frame,
  failure and resource samples (`lotor_bake_status` and the durable 60 s
  sample file today).
- Collect: which artifacts are terminal (checkpoint DB, `MANIFEST.txt`,
  `SHA256SUMS`, `storage-analysis.json`), where they land, and how a
  coordinator names them by revision.

Do this on Ruoff (the host with a Forgejo runner and `/tank` free capacity).
Use a bounded frame slice (e.g. 1,008 frames, the measured representative)
with the established budget ceilings. No new tool, store, or clock.

Deliverables
- A dated operator trace under `docs/archaeology/witness/` recording the
  launch inputs, observation receipts, and collected artifact hashes.
- A checklist of the questions a coordinator must answer for each of
  launch / observe / collect.

Tests
- The bake completes, suspends, or terminates with a recorded reason.
- Every coordinate the trace lists is backed by either an existing entry
  point or an explicit record of the missing piece (none may be invented).
- Optionally repeat the same trace on Mini for constrained-host evidence.

Done When
- [ ] One disposable Terraka run launched, observed, and collected on Ruoff
      via the existing entry point.
- [ ] Trace records inputs, host load, resource limits, exit-or-suspension
      status, and artifact hashes.
- [ ] The launch/observe/collect contract lists only existing seams plus
      explicit gaps.

#### I.a

Risks: the current surface has no commission/pause/stop/recover tool (the
capability matrix marks it `M`). The trace must not invent one; it records
where the coordinator's controls stop and what an operator does today
(e.g. statement-level world registration / container recreate in the mini
runbook).

#### I.b

Risks: collection is manual and external (W2 archaeology preserved
checkpoints by hand). The trace records the collection path as-is and names
what a coordinator would need to automate it later - but no automation is
built in Phase I.

---

### II - PMP ideas against the operator trace

Status: Deferred

Problem
Decide which PMP manifest, dependency, and retry ideas are already served by
the Lotor/Janet surface and which are genuinely new, once the Phase I trace
exists.

Approach
Compare PMP concepts (`Post /plan` manifest array, `wait_for` dependencies,
`retry.max_attempts`, `on_failure`/`on_success` handlers, session subjects,
`Get /state` / `Get /diff` / `Get /logs`) against the Phase I launch /
observe / collect trace. Classify each as served, partially served (with the
gap marked), or new. The bridge primitives (`ClockStep`, `SnapshotRestore`,
`ClockPause`) are treated as implementation details of the Janet surface,
not as launch/apply/cancel semantics on their own.

Deliverables
- A PMP-vs-trace table in the catalog (`docs/archaeology/`), one row per idea.
- Conformance note per claimed match: the conformance test or known-good
  caller that would prove it (e.g. `test_bindings.py`,
  `test_planter_roundtrip.py`, or an existing Lotor/Janet integration test).

Tests
- Every "served" row cites the Phase I receipt or an existing passing caller.
- Every "new" row is justified by a gap in the Phase I trace.

Done When
- [ ] PMP manifest / dependency / retry ideas triaged against the trace.
- [ ] Each claimed match names its conformance test or known-good caller.

---

### III - Silver vs Wootz comparison (current runner)

Status: Deferred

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
- [ ] The comparison uses pinned inputs and preserves the original specimens.
- [ ] Comparison metrics and hashes recorded with exact pins.

---

### IV - Route recommendation

Status: Deferred

Problem
Choose one of the three routes with evidence gathered in Phases I-III.

Approach
Evaluate:
1. Revive the old executor: rejected on current evidence - `driver::execute`
   runs a stub (`python3 -c "print('Executing phase')"`), `Post /apply` is
   unimplemented, and running it duplicates Janet's world authority.
2. Reuse its protocol behind the existing entry point: recomputed from the
   Phase I trace, not from bridge-message analogies; the trace decides
   whether PMP requests can be a thin layer over Lotor's bake/Job surface.
3. Carry the useful ideas into a new implementation: fallback if the trace
   exposes no existing seam for launch/observe/collect and the gap is worth
   closing.

Deliverables
- Decision recorded in the Decision Log below with the Phase I-III evidence.

Tests
- Recommendation is internally consistent with the Phase I-III results.

Done When
- [ ] One route recommended; reasons cite Phase I-III evidence.
- [ ] The chosen route keeps Janet's world authority and frame clock behind
      the existing boundary.

---

## Alternatives Considered

- Building a bridge-message conformance probe first (the earlier draft's thin
  adapter). Rejected: it mapped launch/apply/cancel onto brick-layer
  primitives (`BindToMandate` + `ClockStep`, `SnapshotRestore`, `ClockPause`),
  which are implementation details, not workload semantics. The operator
  trace must come first.
- Building a full PMP server shim in front of Janet. Rejected: heavier than
  a thin layer over the existing entry point and invites a second authority.
- Folding the witness into the existing overnight bake. Rejected: the
  2,880-frame bake requires explicit authorization; a bounded disposable run
  is the review-safe witness.

---

## Decision Log

| Date | Decision | Reason |
| --- | --- | --- |
| 2026-11-30 | Defer Planter revival and keep the next bake on Janet/Lotor | The current runner can supply the operator trace. Revisit Planter when a recurring coordination need is concrete. |
| 2026-11-30 | Phase I is an operator trace (launch/observe/collect through the existing Lotor or Job entry point) on Ruoff, not a bridge-message conformance probe | Pausing the clock does not cancel a workload and restoring a snapshot does not apply a deployment; the useful layer is the operator surface. Answer the operational question first, then re-read PMP ideas against the trace. |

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

- The trace and any later implementation may import only artifacts built from
  janet at `d507bac`; no new cross-repo dependency.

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
| [+] | I | medium | Operator trace: launch/observe/collect via Lotor/Job entry |
| [+] | II | low | PMP ideas against the trace |
| [+] | III | low | Silver vs Wootz comparison |
| [+] | IV | low | Route recommendation |

---

## Technical Debt

- Old executor route is blocked by stub driver and unimplemented apply.
- Lotor bake commission/pause/stop/recover capability is `M` (missing);
  launch control today is statement-level world registration / container
  recreate, and observation is read-only `lotor_bake_status`.
- Collection is manual and external (W2 archaeology by hand); no automation
  exists yet.
- The bridge primitives (`ClockStep`, `SnapshotRestore`, `ClockPause`) are
  implementation details of the Janet surface, not workload launch/apply/
  cancel semantics; the trace must not mistake them for those roles.
