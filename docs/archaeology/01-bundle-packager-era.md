# Era 1 — Bundle Packager

**Period:** 2026-03-22 → 2026-04-10
**Location:** `/mnt/archive/backups/cleanup/planter`
**Status:** Superseded. The type surface survives as the `plant_bundle` crate.

## Identity

- A standalone Rust crate `planter` v0.1.0 — "Janet tooling for packaging,
  bundling, and publishing Janet content".
- Git history: 8 commits, all linear on `main`, author Scott Russell.
- Final commit `199fcd2` is literally titled **"Moved to plantangenet"** — but
  the commit itself only renames plan files into `plans/finished|future` and
  reformats source. The real move was an extraction of the core types into a
  `plant_bundle` crate in the Plantangenet engine (see below).

## Core Idea

> "A bundle is a versioned, hashable, deterministic package of declarative
> content that can be resolved into a host system's canonical representation."

- **Deterministic content packaging for Janet.**
- `.plant` archives = tar + zstd, bit-identical for identical inputs
  (byte-lexicographic entry order; zeroed mtime/uid/gid/uname/gname; mode 0644;
  no symlinks; BTreeMap everywhere).
- CLI: `planter pack manifest.txt`, `unpack`, `inspect`, `verify`.

## Key Concepts

| Concept | Meaning |
|---------|---------|
| `BundleDocument<TSection>` | Universal immutable bundle envelope |
| `BundleId` | validated `[a-zA-Z0-9_-]` |
| `BundleVersion` | `v1` = legacy DefaultHasher fingerprint; `v2` = SHA-256 (hard cut) |
| `BundleScope` | `Global / Named(String) / Spatial{min,..max} / Domain(BTreeMap)` |
| `BundleFingerprint` | `u64`: first 8 LE bytes of SHA-256 over JSON of `(id, version, scope, sections)`; `description`/`meta` excluded |
| `ChecksumManifest` | per-file SHA-256 payload integrity |
| `DeterministicSection` | marker trait `: Serialize`; BTreeMap-only contract |
| `BundleResolver` | `validate()`/`resolve()`/`resolve_checked()` + validate/resolve law |

## Doctrine (load-bearing walls)

- Determinism non-negotiable: identical content → identical fingerprints and
  archives, across platforms and compiler versions.
- Immutability: `id/version/scope/sections` never change after creation.
- Sections are **content-typed, not consumer-typed** ("named for what it holds,
  not who reads it").
- Bundles are **base contributors, not patches**: execution law
  `R0 = compile(spec, seed) → R1 = apply bundles → R2 = apply patches`.
- **Validate/resolve law**: `resolve()` is the authoritative validation path;
  `validate()` and `resolve()` must never diverge.
- "Fingerprint = identity · Digest = transport integrity · Signature = claim ·
  Trust = policy decision."

## Plans

**Finished:** plan-bundle-crate, plan-bundle-packages, plan-manifest-pack,
plan-typed-section-lanes, plan-wasm-brand-runtime (WASM executors co-packed and
indexed at `<genome>:wasm`), plan-build-pipeline (aspirational CAS pipeline,
never built).
**Future:** plan-archive-resolution, plan-bundle-storage (OCI-aligned
BundleRef/CAS), plan-bundle-trust (signing, TUF/Sigstore-aligned).

## Succession

- Exact snapshots of the extracted core exist at two identical locations
  (`diff -r` empty): `rebuild/redacted/bundle` and
  `intermediary-plantangenet/engine/bundle` → `plant_bundle` crate
  (edition 2024, deps serde/serde_json/sha2/thiserror).
- `plant_bundle` deliberately drops the CLI/integrity/spec tooling: "the
  engine-local bundle contract … without pulling in the full `planter` tooling
  suite".
- `big-planter/source/bundle` is a **separate, older-shaped parallel
  reimplementation** (`BundleVersion(u32)`, `BundleScope` only `Spatial`,
  `DefaultHasher`-based fingerprint) — not a descendant of this crate.
- The **name** "planter" was later reused for the coordination plane (Era 3),
  an unrelated system.

## Notable quotes

- "Do not relax it for convenience — that is how archaeology expeditions are
  born."
- "A bundle document without a resolution contract is just a handsome box of
  lies."
- "Without a written contract, the bundle core will immediately start growing
  antlers in five directions."