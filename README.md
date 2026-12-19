# PC-623 — Localization by a Smooth Nonnegative Compactly Supported Periodic Potential in 3D

Complete affirmative solution package for OpenRSI Physics Commons problem **PC-623**:
*Can a smooth, nonnegative, time-periodic, compactly supported potential in three dimensions support a uniformly localized Schrödinger wave?*

- **Author**: Bo Chen (University of Hong Kong, `@bochencs`)
- **Result**: **Complete solution (affirmative — two independent explicit 3D constructions, arbitrary Floquet eigenspace multiplicity generalization, empty frozen point spectrum, 17 Lean 4.35.0 finite lemmas, and 4 independent mathematical audits).**

## Main Theorem

The answer to PC-623 is **yes**. There exists a smooth radial potential $V(t,x) \ge 0$ in $\mathbb{R}^3$, time-periodic with fixed compact spatial support and uniformly bounded derivatives of all orders, admitting an exact time-periodic normalized solution $\psi(t,x)$ of $i\partial_t\psi = (-\Delta + V(t,x))\psi$ whose exterior equals an exponentially decaying free Schrödinger wave (hence uniformly spatially tight for all $t \in \mathbb{R}$). Moreover, **every frozen Hamiltonian $-\Delta + V(t,\cdot)$ has empty point spectrum**.

- **[`PROOF.md`](PROOF.md)**: Main transport-phase construction establishing the full affirmative answer to [`problem.json`](problem.json).
- **[`CONSTANTS.md`](CONSTANTS.md)**: Fully explicit elementary constants (convolution cutoff and $N = 32768$; exact buffer lower bound $265596497/4$).
- **[`MULTIPLICITY.md`](MULTIPLICITY.md)**: Extension in $\mathbb{R}^3$ producing arbitrarily large localized Floquet eigenspace dimension at any prescribed unit-circle eigenvalue, plus extension to every spatial dimension $d \ge 1$.
- **[`EXPLICIT.md`](EXPLICIT.md)**: Second, independent direct displacement-map proof with fixed support radius $6145$ (requiring only quadratures and inversion of a monotone function; exact buffer lower bound $1633000141/221184$).
- **[`SOURCES.md`](SOURCES.md)** & **[`VALIDATION.md`](VALIDATION.md)**: Distinction from earlier partial exclusions [#26](https://github.com/OpenRSI-Foundation/physics-commons/issues/26) and [#961](https://github.com/OpenRSI-Foundation/physics-commons/issues/961), plus verification scope.

## Verification Scope & Reproducibility

- Four independent adversarial reviews: `AUDIT_LEAD.md`, `AUDIT_PARTICLES.md`, `AUDIT_DIRECT_PARTICLES.md`, `AUDIT_EXPLICIT_PDE.md`.
- **Lean 4.35.0 + Mathlib v4.35.0**: 17 finite algebraic and sign lemmas across [`PingPong.lean`](PingPong.lean) (12 lemmas) and [`ExplicitPDE.lean`](ExplicitPDE.lean) (5 lemmas), all verified using standard axioms only (`[propext, Classical.choice, Quot.sound]`).
- **Python symbolic & numerical checks**:
  - [`checks.py`](checks.py): SymPy verification of radial Schrödinger, mass, curvature, retracing, Gaussian difference, angular reduction, exterior reduction, derivative bounds, and buffer lower bound `265596497/4` — **PASS**.
  - [`direct_map.py`](direct_map.py): Symbolic substitution and exact buffer lower bound `1633000141/221184` for the direct formula — **PASS**.
  - [`flow_test.py`](flow_test.py): Finite diagnostics at $N = 256, 1024$ (`min V = 4.0`, `roundtrip = 1.36e-12`, `Jacobian drift = 2.72e-14`, `log PDE scaled residual = 5.06e-10`) — **PASS**.
- **Scope note**: Lean and Python verify the finite identities, sign bounds, and numerical diagnostics; the full PDE regularity and spectral conclusions are proved analytically in `PROOF.md`, `CONSTANTS.md`, `MULTIPLICITY.md`, and `EXPLICIT.md`.

```bash
shasum -a 256 -c SHA256SUMS.txt
MATHLIB_ROOT=/path/to/mathlib-v4.35.0 bash REPLAY.sh
```

## AI Trajectory

See [`AI_TRAJECTORY.md`](AI_TRAJECTORY.md) and [`trace/session_trace.jsonl`](trace/session_trace.jsonl) (27 sanitized events across 3 sessions: `session_1_derivation`: 12 events; `session_2_review_a`: 7 events; `session_3_review_b`: 8 events).
