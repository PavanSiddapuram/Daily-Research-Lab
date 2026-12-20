# DRL-2026-0001 — Optimal exponent in RAM-to-multitape-space simulation

- **Created:** 2026-12-20
- **Domain:** Theoretical computer science / fine-grained complexity
- **Status:** likely-open-provisional
- **Source:** Sibgatullin and Williams, ECCC TR26-366 (2026-12-09)
- **Primary source:** https://eccc.weizmann.ac.il/report/2026/366/

## Question

Determine the supremal exponent
[
arepsilon^* = sup{arepsilon geq 0:
mathrm{RAMTIME}[n]subseteq mathrm{SPACE}[widetilde O(n^{1-arepsilon})]}.
]

The exact machine models, uniformity conventions, and simulation overhead must be fixed from the report before formalizing this statement.

## Why it matters

The report describes the largest achievable exponent as a major open problem. Its abstract mentions a recent preprint claiming a simulation for (arepsilon=1/5). A sharp value would clarify the power of random access relative to multitape space-efficient simulation.

## Evidence and prior art

- Search date: 2026-12-20.
- Queries: `Fine-Grained P-Completeness Sibgatullin Williams 2026`; `RAMTIME[n] SPACE epsilon 1/5`; `largest epsilon RAM multitape space simulation`.
- Consulted: ECCC report page and accessible PDF, plus ECCC latest report index.
- Limitation: cited (arepsilon=1/5) preprint not independently identified and read; full report needs detailed review.

## Current progress

The quantitative target has been extracted. No new upper/lower bound, reduction, proof, or computation exists.

## Verification

Lean unavailable / not run. No proof claimed.

## Next actions

1. Read full TR26-366.
2. Identify the referenced (arepsilon=1/5) preprint.
3. Reconstruct model definitions and assumptions.
4. Map all known bounds and barriers.
5. Choose a restricted subproblem only after the map is complete.
