# DRL-2026-0005 — Stability of finite-support identification from MMSE curves

- Stable ID: DRL-2026-0005
- Domain: Information theory, probability, inverse problems
- Status: novelty-unresolved
- Created: 2026-12-22
- Related source: Jose Antonio Lara Benitez, A counterexample to the MMSE conjecture, arXiv:2612.27963 (2026-12-17), https://arxiv.org/abs/2612.27963

## Question

For centered finitely supported laws on a bounded interval, does exact identification from an MMSE curve imply a quantitative stability bound for recovering the law from an approximately known curve on a compact positive-SNR interval?

A candidate formulation is d(mu, nu modulo translation/reflection) <= Phi(norm(m_mu - m_nu)), where Phi tends to zero with the curve error. Fix support size, support radius, SNR interval and probability-law metric before making a theorem claim.

## Motivation

The cited preprint reports global non-identifiability for certain countably supported laws, alongside finite-support identification from MMSE values on an infinite positive-SNR set among compactly supported laws. Exact injectivity and stable inversion are distinct questions.

## Prior art

Queries on 2026-12-22:
- "A counterexample to the MMSE conjecture" Lara Benitez
- "minimum mean square error curve inverse problem stability identifiability Gaussian noise"
- "MMSE function determines input distribution finite support Gaussian channel"

Sources:
- https://arxiv.org/abs/2612.27963
- https://collaborate.princeton.edu/en/publications/estimation-in-gaussian-noise-properties-of-the-minimum-mean-squar/

The preprint abstract reports Lean 4 formalization and five proof checkers. We have not inspected or rerun those artifacts. Novelty of the proposed stability question is not established.

## Initial mathematical concerns

Potential ill-conditioning may occur when atoms collide or mixture weights approach zero. A uniform stability modulus may fail without separation and weight lower bounds. This is a research concern, not a proved obstruction.

## Work performed

Problem reframed as quantitative inverse stability. No proof, numerical test or Lean formalization performed.

## Next actions

1. Inspect full preprint and formalization.
2. State finite-support identification theorem precisely.
3. Analyze local parameter-to-MMSE map and degeneracies.
4. Test whether separation and weight constraints yield a stable inverse.
5. Search inverse-problem and statistical identifiability literature before claiming novelty.
