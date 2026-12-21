# DRL-2026-0003 — Independent Evaluation of Autonomous Theorem-Discovery Systems

- Domain: AI for mathematics, formal methods, science-of-science
- Created: 2026-12-21
- Status: partial-progress
- Source: Wang et al., *AFTD: An Open Programme for Auto-Formalizing Theoretical Domains*, arXiv:2612.25922 — https://arxiv.org/abs/2612.25922

## Question

Can a preregistered, blinded, statistically defensible protocol independently evaluate autonomous theorem-discovery systems on formal correctness, semantic faithfulness, novelty, significance, reproducibility and cost?

## Motivation

AFTD reports extensive Lean-accepted output but explicitly notes the absence of blind field-researcher evaluation, random-sample expert audits, cost-per-result measures and matched-budget baselines. Lean proves the encoded proposition, not that it faithfully captures a source or is novel and important.

## Proposed protocol

1. Freeze a dated system snapshot and preregister sampling/scoring.
2. Draw a stratified random sample of reported results.
3. Blind reviewers to system identity and self-ratings.
4. Obtain two independent domain reviews; adjudicate disagreements.
5. Rebuild formal artifacts in clean environments.
6. Report agreement, confidence intervals, error rates, reviewer effort and compute cost.
7. Compare systems under matched tasks and budgets.

## Adversarial concerns

Blinding may fail through recognizable statements/citations; significance is field-dependent; small samples may miss rare high-impact results; correctness, fidelity, novelty and significance are distinct.

## Search record — 2026-12-21

Queries:
- `"AFTD" "An Open Programme for Auto-Formalizing Theoretical Domains"`
- `"autonomous theorem proving" blind expert evaluation research quality`
- `"theorem discovery" evaluation novelty significance expert review`

Consulted:
- https://arxiv.org/abs/2612.25922
- https://alphabell.com/radar/2026-12-20/

Coverage is preliminary. A systematic review of theorem-prover benchmarks, expert elicitation and science-of-science methods remains necessary.

## Verification and next steps

No Lean proof, empirical study or expert review. Novelty not established. Review evaluation literature, specify sample size and rubric, and seek human collaborators before recruiting participants.
