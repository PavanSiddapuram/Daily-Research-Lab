# DRL-2026-0006 — Robustness audits for autonomous scientific-discovery verifiers

- Stable ID: DRL-2026-0006
- Domain: AI for science, formal verification, scientific methodology
- Status: partial-progress
- Created: 2026-12-22

## Question

For a scientific benchmark task with frozen reference result and programmatic verifier, how should one measure and bound verifier false acceptance and false rejection under a declared submission distribution, using independent expert adjudication and adversarially generated submissions?

## Motivation

OpenPhysics-Bench reports 50 tasks across seven physics subdomains, including 41 open research problems, and describes expert review, adversarial verifier testing and trajectory audits. Its public repository documents checker corrections, rescoring and source-access audits. These are important operational lessons for the Unified Discovery Engine.

## Prior-art investigation

Queries on 2026-12-22:
- "OpenPhysics-Bench Measuring Autonomous AI Research at the Frontier of Physics"
- "OpenPhysics-Bench verifier corrections adversarial submissions source audit"
- "autonomous scientific discovery benchmark verifier robustness false positive evaluation"

Sources:
- Chen et al., https://arxiv.org/abs/2612.18501 (submitted 2026-12-11)
- https://github.com/OpenRSI-Foundation/openphysics-bench
- https://huggingface.co/datasets/OpenPhysics-Bench/openphysics-bench

Repository history includes checker corrections on December 3–4, 2026, with some run scores changing and source-audit adjustments. This illustrates that benchmark scores are version-dependent.

## Proposed audit dimensions

- Soundness: invalid submissions must not be accepted.
- Completeness: valid improvements should not be rejected by an overly narrow checker.
- Semantic fidelity: formal statement and verifier must match intended scientific claim.
- Provenance integrity: source cutoffs and allowed information are respected.
- Version stability: checker changes trigger documented rescoring and history preservation.
- Adjudication quality: sampled outputs receive independent expert review.

Adversarial test coverage is not a proof of verifier soundness; any measured rate is conditional on the attack and sampling distribution.

## Work performed

Identified failure categories and sketched a versioned audit record. No benchmark tasks downloaded or executed, no empirical error rate measured, and no expert adjudication performed.

## Next actions

1. Review the benchmark paper and checker change history.
2. Build a failure-mode taxonomy from documented corrections.
3. Design a small toy benchmark with known valid and invalid submissions.
4. Pre-register sampling and expert adjudication.
5. Measure error rates only after independent ground truth is available.
