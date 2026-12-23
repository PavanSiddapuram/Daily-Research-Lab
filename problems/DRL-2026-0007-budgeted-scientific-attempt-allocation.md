# DRL-2026-0007 — Budgeted Allocation of Scientific Attempts with Delayed Expert Review

- **Stable ID:** DRL-2026-0007
- **Created:** 2026-12-23
- **Domain:** Theoretical computer science, online learning, meta-science
- **Status:** novelty-unresolved

## Question

Let $K$ candidate research problems have unknown validated-yield probabilities $p_i$, attempt costs $c_i$, and delayed expert-review outcomes. Under total budget $B$ and finite review capacity, design an adaptive policy maximizing expected independently validated scientific value. Characterize regret or approximation under explicit assumptions about feedback delay, machine-generated signals, reward stationarity, and review capacity.

This is a proposed model, not an established open problem. The outcome must distinguish a formally valid proof from a novel and scientifically significant result.

## Why it matters

FAR (Zheng et al., arXiv:2608.16977) frames mathematical discovery as an effort-allocation problem. Existing bandit literature already treats delayed feedback and budgeted costs separately. The research opportunity, if any, lies in a precise combination and a nontrivial guarantee—not in renaming known bandits.

## Prior art checked (2026-12-23)

- Query: `"The Problem Is the Problem" Find Attempt Recommend mathematical discovery FAR arXiv`
- Query: `FAR literature-to-review cascade 5245 combinatorics papers 6453 conjectures`
- Query: `multi armed bandit allocation theorem proving open conjectures expert review delayed feedback research`
- Query: `active learning budget allocation scientific hypothesis testing multi armed bandits literature review`

Sources:
- Zheng et al., https://arxiv.org/abs/2608.16977
- Guha, Munagala, Pal, https://arxiv.org/abs/1011.1161
- György and Joulani, https://proceedings.mlr.press/v139/gyorgy21a.html
- Heyden et al., https://doi.org/10.1145/3637528.3671833
- Seldin et al., https://proceedings.mlr.press/v30/Seldin13.html

## Initial analysis

Separate latent expert-validated reward from machine-visible intermediate signals. Machine self-assessment must not be used as ground truth. Existing delayed-feedback and budgeted-bandit results are strong adjacent prior art. No regret bound derived; no simulation or Lean formalization performed.

## Novelty and verification

Novelty unresolved. No theorem, proof, or empirical result claimed. Literature coverage is preliminary, and the exact stochastic/adversarial model remains to be fixed.

## Next actions

1. Specify reward and feedback variables.
2. Define the review-delay and budget model.
3. Search best-arm identification, combinatorial bandits, active learning, and delayed expert-label literature.
4. Only then formulate a candidate theorem.
