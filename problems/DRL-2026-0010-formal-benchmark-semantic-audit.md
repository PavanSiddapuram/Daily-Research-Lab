# DRL-2026-0010 — Semantic defect detection in formal mathematics benchmarks

- **Created:** 2026-12-24
- **Domain:** Formal methods, theorem proving, AI evaluation
- **Principal status:** partial-progress
- **Novelty confidence:** unresolved
- **Evidence maturity:** motivated by published audit findings; proposed protocol not yet implemented.

## Precise research question

Given an informal mathematical specification I and a Lean proposition F intended to encode it, can a reproducible combination of static checks, controlled specification mutations, bounded countermodel search and blinded expert review detect semantic mismatches with measured precision and recall?

Defect classes include:
- missing or weakened hypotheses;
- altered conclusion strength;
- vacuity or inconsistent assumptions;
- unintended degenerate models;
- hidden axioms or placeholders;
- domain, variable or quantifier mismatch;
- invalid equivalence or coercion assumptions.

## Why it matters

Lean's kernel checks proof validity relative to the encoded proposition. It does not by itself establish that the proposition faithfully represents the intended informal theorem.

The 2026 paper *Faults in Our Formal Benchmarking* (arXiv:2606.29493) reports 4,833 findings, including 398 mechanically certified issues such as counterexamples, vacuous theorems and unsound axioms, as well as semantic defects.

Source: https://arxiv.org/abs/2606.29493

## Prior-art investigation

Search date: 2026-12-24.

Exact queries:
- `Lean formal proof semantic statement verification mathematical theorem specification audit`
- `Faults in Our Formal Benchmarking Dataset Defects Evaluation Failures in Lean Theorem Proving`
- `Thinking Like a Mathematician Counterexample Guided Bidirectional Reasoning for Mathematical Discovery`
- `Discovering mathematical concepts through a multi-agent system homology polyhedral data`

Additional sources:
- https://leanprover.github.io/theorem_proving_in_lean4/Introduction/
- https://arxiv.org/abs/2611.37608
- https://arxiv.org/abs/2603.04528

Search coverage is incomplete. No exhaustive review of all benchmark-audit literature has been performed.

## Proposed method

1. Freeze and version informal/formal statement pairs.
2. Generate controlled mutations of hypotheses, domains, conclusions and definitions.
3. Run static checks and finite-model/counterexample searches where soundly applicable.
4. Have experts independently label semantic fidelity without seeing automated scores.
5. Measure per-defect precision, recall, reviewer agreement and audit cost.
6. Turn false positives and false negatives into regression tests.

Finite model finding can expose counterexamples in searched finite domains; it cannot establish arbitrary infinite-domain equivalence.

## Attempts and verification

- No benchmark corpus downloaded or re-evaluated.
- No Lean project executed.
- No new counterexample produced.
- No empirical precision/recall claims.
- No independent expert annotation performed.

## Outcome

Partial progress only. The research question is motivated by existing audit work; novelty of the proposed evaluation design is not established.

## Next actions

Read the full audit paper and checker implementation, define the defect taxonomy, create a small expert-labelled seed set, and evaluate mutation tests before making any performance claim.
