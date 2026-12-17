# Daily Research Lab

A disciplined research program exploring under-investigated problems in mathematics, theoretical and applied computer science, physics, and interdisciplinary science.

**Core principle:** never confuse a generated conjecture with a theorem, a plausible proof with a verified proof, or an incomplete literature search with proof of novelty.

## Research cadence

- **Daily run:** approximately 08:00 Asia/Kolkata (IST).
- **Target:** investigate two candidate problems per run.
- **Log every run**, including days with no breakthrough.
- **Publish solutions only after rigorous checking and documented prior-art investigation.

The long-term direction is the **Unified Discovery Engine**. Its reference architecture is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), the staged strategy is in [docs/ROADMAP.md](docs/ROADMAP.md), and the canonical research data contract is in [docs/RESEARCH-DATA-MODEL.md](docs/RESEARCH-DATA-MODEL.md). The schedule is maintained in [docs/SCHEDULE.md](docs/SCHEDULE.md). Every daily execution must append an entry to [research-log/](research-log/), using [templates/DAILY-LOG.md](templates/DAILY-LOG.md).

## Research domains

1. Mathematics: combinatorics, graph theory, number theory, discrete geometry, topology, probability.
2. Theoretical computer science: algorithms, complexity, distributed systems, programming languages, verification, information theory.
3. Physics: statistical physics, condensed matter, quantum theory, nonlinear systems, fluid dynamics.
4. AI and mathematical foundations: learning theory, optimization, expressivity, information geometry, formal reasoning.
5. Interdisciplinary problems: manufacturing, materials, biology, climate, control, and complex systems.

## Daily workflow

1. Discover two potentially underexplored candidates.
2. Formulate each problem precisely, including assumptions and definitions.
3. Search relevant scholarly literature, preprints, books, databases, and theorem libraries.
4. Record search terms, sources, date, coverage, and unresolved uncertainty.
5. Attempt proofs, reductions, counterexamples, computational experiments, and alternative formulations.
6. Formalize in Lean 4 + Mathlib when appropriate and available.
7. Adversarially review every proposed argument.
8. Record the result, including negative results and next steps.

## Evidence standards

A problem is not confirmed open merely because a quick search finds no solution. Use a calibrated assessment:

- **Prior art found:** relevant known results exist; explain the relationship.
- **Likely open (provisional):** investigation found no resolution, but search coverage is incomplete.
- **Open status well-supported:** substantial targeted literature review and expert/source cross-checks found no resolution; still not a proof that no result exists anywhere.
- **Novelty unresolved:** insufficient evidence; do not claim novelty.

A result is **solved** only when its precise statement, proof, assumptions, prior-art assessment, and independent sanity checks are documented. A Lean result is **machine-verified** only if it actually compiles in a recorded Lean/Mathlib environment. If Lean is unavailable, mark the code **uncompiled**.

## Repository layout

```text
docs/                 Research protocol and schedule
research-log/         One dated log per daily run
problems/             Individual candidate problem dossiers
discoveries/          Reviewed, reproducible results
lean/                 Lean projects and formal proofs
experiments/          Reproducible computational experiments
literature-reviews/   Focused prior-art reviews
templates/            Reusable research templates
```

## Daily record naming

Use ISO dates: `research-log/YYYY-MM-DD.md`. Never overwrite an earlier daily record. If a run is repeated, append a clearly timestamped addendum to that date's file.

## Research integrity

- Never fabricate citations, results, proofs, formal verification, or experiments.
- Distinguish established facts, conjectures, heuristic evidence, and speculation.
- Record failed approaches; they are useful research data.
- Do not optimize for the number of claimed solutions. Optimize for trustworthy progress.
