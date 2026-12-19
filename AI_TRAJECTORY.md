# AI Trajectory — PC-623

- **Problem**: PC-623 — *Localization by a smooth nonnegative periodic potential in 3D*
- **Contributor**: Bo Chen (University of Hong Kong, `@bochencs`)
- **Primary Model**: GPT-6 series (`xhigh`)
- **Harness**: Codex CLI (local analytical derivation, two independent constructions, Lean 4.35.0 formalization of 17 finite lemmas, SymPy/NumPy/SciPy verification, and four independent adversarial reviews)
- **Trace file**: [`trace/session_trace.jsonl`](trace/session_trace.jsonl)
- **Sessions recorded**: 3 (`session_1_derivation`: 12 events; `session_2_review_a`: 7 events; `session_3_review_b`: 8 events)
- **Total events**: 27 (`assistant_message`: 4, `reasoning_summary`: 1, `tool_call`: 13, `tool_output`: 9)
- **UTC time span**: `2026-12-19T13:51:53.290Z` to `2026-12-19T14:13:45.797Z`

## Summary of Sessions

1. **Derivation, explicit construction & Lean/Python verification (`session_1_derivation`, 12 events)**:
   - Constructed two independent smooth, compactly supported, everywhere nonnegative, time-periodic radial potentials in $\mathbb{R}^3$ (with all derivatives bounded, exponentially decaying free exterior, and empty point spectrum for every frozen Hamiltonian) admitting exact periodic normalized Schrödinger solutions (`PROOF.md`, `CONSTANTS.md`, `MULTIPLICITY.md`, `EXPLICIT.md`).
   - Verified 17 finite identities and inequalities in Lean 4.35.0 (`PingPong.lean`: 12 lemmas; `ExplicitPDE.lean`: 5 lemmas, standard axioms only) and verified symbolic identities + direct map + finite-difference flow diagnostics (`checks.py`, `direct_map.py`, `flow_test.py`).
2. **Independent adversarial reviews (15 events across review sessions)**:
   - Audited both the transport-flow proof (`AUDIT_LEAD.md`, `AUDIT_PARTICLES.md`) and the direct displacement-map proof (`AUDIT_DIRECT_PARTICLES.md`, `AUDIT_EXPLICIT_PDE.md`).

## Privacy & Hygiene

The exported trace in `trace/session_trace.jsonl` contains only sanitized problem-specific derivation, verification, and audit events for PC-623, with all local machine paths, credentials, unrelated tasks, and user/system wrapper prompts removed.
