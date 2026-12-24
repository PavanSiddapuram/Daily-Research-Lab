# DRL-2026-0009 — Formal statement fidelity audit for the BSD rank claim

- **Created:** 2026-12-24
- **Domain:** Arithmetic geometry, formal verification, mathematical foundations
- **Principal status:** partial-progress
- **Novelty confidence:** Not applicable to the audit target; no new mathematical theorem claimed.
- **Evidence maturity:** public manuscript and official Clay acknowledgement reviewed; full formal source audit not yet performed.

## Research question

The OpenAI manuscript dated 2026-12-19 states that for every elliptic curve E/Q, the algebraic rank of E(Q) equals the analytic order of vanishing of L(E,s) at s=1.

Our question is whether the public Lean formalization faithfully encodes that intended statement, including all definitions, hypotheses, quantifiers, custom structures, and dependencies.

This dossier does not claim the BSD result is false or defective. It defines an independent audit task.

## Evidence reviewed

1. OpenAI manuscript: https://github.com/openai/math/tree/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026
2. OpenAI repository README: https://github.com/openai/math
3. Clay official problem page: https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/
4. Clay official update: https://www.claymath.org/
5. Lean theorem-proving introduction: https://leanprover.github.io/theorem_proving_in_lean4/Introduction/
6. Benchmark semantic-defect audit: https://arxiv.org/abs/2606.29493

## Key observations

- The manuscript states the rank equality as its Theorem 1.1.
- It separately states that it does not determine the refined leading coefficient in general.
- The Clay Institute acknowledges the December 19 release and formal verification, while emphasizing the need for rigorous human understanding.
- OpenAI's repository README characterizes the collection as raw research data and reports that not all results have Lean formalizations.
- A formal proof of a Lean proposition alone does not establish that the proposition faithfully captures the intended natural-language claim.

## Audit plan

1. Pin the exact repository commit, Lean toolchain and Mathlib revision.
2. Locate the exact BSD theorem declarations and their imports.
3. Trace all custom structures and definitions for elliptic curves, rational points, rank, L-functions and analytic order.
4. Check theorem quantifiers and assumptions against the manuscript and official problem statement.
5. Inspect axioms, placeholders, noncomputable definitions and any external trust boundary.
6. Build in a clean environment.
7. Seek independent review by an arithmetic geometer and a Lean specialist.

## Attempts and limitations

The manuscript introduction and repository README were inspected. The full Lean formalization was not downloaded, compiled or semantically audited in this run. No counterexample or defect was found. No defect is alleged.

## Verification status

- Lean compilation: not run; runtime unavailable in this run.
- Independent mathematical review: not performed.
- Formal statement equivalence: not established.
- Claim status: the manuscript makes a rank-equality claim; Clay acknowledges the release but this lab has not independently validated the proof.

## Next actions

Perform file-level source tracing and pinned-build reproduction before drawing any conclusion about correctness or formal fidelity.
