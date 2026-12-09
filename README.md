# SLIME-Core

**Deterministic Actuation-Point Membrane (CoreXalt Public Engine Layer)**

**SLIME-Core** is the public execution-membrane specification and reference
foundation of the CoreXalt / SYF ecosystem, derived from the
**Anathema-Breaker** deterministic resolution core.

It carries deterministic boundary enforcement to the point of effect.
Downstream product assemblies (such as SLIME-Enterprise, SAFA, and managed
editions) build on SLIME-Core rather than bypassing intermediate primitives.

This repository exists to make the actuation membrane:
- explicit
- inspectable
- verifiable

**Anathema-Breaker is the core. SLIME-Core is the membrane.**

Try the [SLIME Live demo](https://www.corexalt.com/slime-live) to see an action verdict and its audit receipt.

Explore the [WAX research lab](https://www.corexalt.com/wmw) for signed agent memory and recall.

---

## Public Engine Layer

SLIME-Core completes the **CoreXalt** public engine lineage:

```text
SYF-Core -> SYF-Gate -> SYF-Shield -> Anathema-Breaker -> SLIME-Core
```

This layer remains public so the design invariants, lineage, and audit surface
are inspectable. Applied product editions are packaged, signed, and distributed
separately from the public engine layer.

---

## Architectural Lineage

Ecosystem chronology:

1. **SYF-Core** — foundational design invariants (thermodynamics-inspired)
2. **SYF-Gate** — structural admissibility primitive
3. **SYF-Shield** — capacity, progression, and irreversibility primitive
4. **Anathema-Breaker** — deterministic Rust `no_std` synthesis of Gate + Shield
5. **SLIME-Core** — actuation-point membrane derived from Anathema-Breaker (this repo)

SLIME-Core is a **downstream derivation of Anathema-Breaker** that bridges the
deterministic core to effect boundaries.

- **Anathema-Breaker** provides the deterministic typestate resolution core.
- **SLIME-Core** defines the actuation-point membrane and reference runner
  that expose that core at the effect boundary.

See `ARCHITECTURE_SECURITY_MODEL.md` and `KNOWN_LIMITATIONS.md` for the full
per-layer security model and explicit boundaries.

---

## Naming Convention

To avoid ambiguity across the ecosystem:

- **SLIME-Core** — the public specification and reference foundation in this repository.
- **SLIME v0** — a specific tagged baseline of SLIME-Core.
- **SLIME** — shorthand used in product/integration contexts; prefer **SLIME-Core** in technical and cross-repo references.

---

## Reading Notice

SLIME-Core is frequently misinterpreted.

It is **not**:

- a network firewall
- a general-purpose runtime or orchestrator
- a mutable policy engine
- an AI behavioral alignment system
- a monitoring or observability layer

SLIME-Core does **not** rely on steering probabilistic behavior.

> It defines structural boundaries at the actuation layer so out-of-policy effects are unrepresentable within the enforced interface.

---

## What SLIME-Core Defines

SLIME-Core encodes:

- structural effect constraints
- invariant-preserving state transitions
- explicit representability boundaries
- fail-closed rejection conditions (`IMPOSSIBLE`)

---

## Repository Structure

```text
SLIME-Core/
├── specs/       # Reference specifications (source of truth, documentation-only)
├── noncanon/    # Reference executable runner (standalone, exploratory, non-authoritative)
├── notes/       # Supporting design notes
└── *.md         # Architecture, security model, conformance, and known limitations
```

Notes:
- `specs/` is the normative reference specification.
- `noncanon/` exists for local experimentation and testing.
- This repository does not ship a full hosted runtime service.

---

## What SLIME-Core Is NOT

SLIME-Core does **not**:

- execute arbitrary user workflows
- evaluate dynamic administrative policies
- expose production SaaS APIs
- bundle provider-specific integrations

---

## Relationship to SAFA

SLIME-Core and [SAFA](https://github.com/AnathemaOfficial/SAFA) are
complementary layers:

- **SLIME-Core** defines what effects are structurally representable at the boundary.
- **SAFA** evaluates application-level policy predicates for agent integrations.

Both are composable, model-agnostic, and usable independently.

---

## Reference Runner (`noncanon/`)

The `noncanon/` directory provides a minimal executable model to demonstrate
evaluation mechanics and support testing. It is illustrative and
non-authoritative; the reference specification remains in `specs/`.

---

## Design Principles

- **Structural over behavioral** — enforce explicit interface boundaries instead of trusting model intent.
- **Fail-closed by default** — ambiguity or missing proof resolves to rejection.
- **Specification first** — contracts and invariants are documented explicitly alongside `KNOWN_LIMITATIONS.md`.
- **Product isolation** — no vendor or LLM-provider lock-in inside the core specification.

---

## For Developers & Researchers

SLIME-Core is useful for:

- designing deterministic effect boundaries around autonomous agents
- reasoning about actuation-point invariants and fail-closed interfaces
- inspecting how CoreXalt separates probabilistic reasoning from deterministic execution

Suggested reading order:

1. Read `ARCHITECTURE_SECURITY_MODEL.md` and `KNOWN_LIMITATIONS.md`
2. Inspect `specs/`
3. Explore `noncanon/` for executable reference experiments

---

## Status

Active development. Specification and reference tooling evolve alongside
formalization and verification work.

---

## License

Apache License 2.0 — see [LICENSE](./LICENSE).
