# DRL-2026-0015 — Reliability of AI proof evaluators under expert-label uncertainty

- **Created:** 2026-12-27 (Asia/Kolkata)
- **Domain:** Mathematical research methodology, AI evaluation, formal verification
- **Status:** candidate; novelty-unresolved
- **Stable question ID:** DRL-2026-0015

## Precise research question

For a benchmark of research-level mathematical submissions containing natural-language proofs, computer-algebra artifacts, and formal proof developments, how accurately can an AI evaluator classify correctness and completeness when the reference labels are themselves uncertain?

A concrete study design is:

1. Draw a stratified sample of submissions across artifact types and difficulty levels.
2. Obtain at least three independent, blinded domain-expert assessments per artifact using a preregistered rubric (correct/complete, partial, major issue, unable to assess).
3. Record reviewer expertise, confidence, rationale, and claim-level objections without revealing model verdicts or other reviewers' labels.
4. Adjudicate disagreements with a documented process while retaining the pre-adjudication labels.
5. Compare one-shot AI judging and structured multi-artifact evaluation against both individual ratings and adjudicated labels.
6. Report inter-rater agreement, class-conditional false-accept rates, false-reject rates, abstention/coverage, calibration, confidence intervals, and sensitivity to the adjudication rule.

The target is not simply a higher aggregate accuracy. It is to quantify how uncertainty in expert reference labels changes claims about AI-evaluator performance, especially false acceptance of incomplete or semantically mismatched proofs.

## Motivation and overlooked angle

The Ramanujan Challenge evaluation paper reports an AI-assisted pipeline for natural-language proofs, CAS code, and Lean formalizations. Its abstract reports false-positive verdict reductions from 23% to 6% for natural-language proofs and improved judgment accuracy for supporting code from 46% to 58%. A detailed public account of the paper's evaluation methodology reports one human evaluator per artifact without cross-checking, due to time and cost constraints.

This creates a measurement issue: an AI judge's agreement with a single human label is not necessarily accuracy against a stable mathematical ground truth. The reference label may be wrong, underspecified, or dependent on the evaluator's specialty. The problem is especially important when the benchmark is used to claim that an AI research system can validate its own discoveries.

Cogentic provides a contrasting architecture: its paper describes multiple specialized adversarial verifiers, and Google's December 18, 2026 research post says reported results were either verified by domain experts or formally machine-checked. However, the sources inspected here do not establish a common multi-rater reliability protocol or directly comparable evaluator calibration results.

This dossier proposes an empirical methodology, not a new theorem and not a claim that existing systems lack all expert review.

## Prior-art investigation

**Date searched:** 2026-12-27 (Asia/Kolkata)

**Exact queries:**
- "Ramanujan Challenge Results" false positive 23% 6% proof evaluation benchmark independent verification
- "one human evaluator" "Ramanujan Challenge" proof evaluation pipeline 2610.40551
- site:arxiv.org/abs/2610.40551 "human evaluator" cross-check
- "Cogentic" "verified ledger" proof discovery evaluation metrics orchestration 2026
- "Formal Conjectures" Lean benchmark formalization fidelity taxonomy translation underspecified source
- "AI mathematical proof evaluation" inter-rater agreement expert reviewer benchmark correctness

**Databases/catalogues and sources consulted:**

1. Alan Sorani et al., *Ramanujan Challenge Results: AI-Assisted Evaluation Pipeline for Multi-Format Proofs*, arXiv:2610.40551, submitted 2026-10-29. https://arxiv.org/abs/2610.40551 — abstract reports the challenge setting, proof/code/formalization evaluation pipeline, and aggregate false-positive/accuracy changes. Accessed 2026-12-27.
2. Detailed paper account and methodology summary: https://www.aimodels.fyi/papers/arxiv/ramanujan-challenge-results-ai-assisted-evaluation-pipeline — reports one human evaluator per natural-language proof and CAS/Lean submission without cross-checking, and provides confusion-count details. This is a secondary account, not the primary paper. Accessed 2026-12-27.
3. Yang Cai et al., *Cogentic: Multi-Agent Orchestration for Automated Proof Discovery*, arXiv:2609.40324, submitted 2026-09-30, revised 2026-10-01. https://arxiv.org/abs/2609.40324 — describes independent prover directions, specialized adversarial verifiers, persistent verified ledger, and expert-verified results. Accessed 2026-12-27.
4. Aranyak Mehta for Cogentic Team, Google Research, *Mathematical proof discovery with Gemini*, published 2026-12-18. https://research.google/blog/mathematical-proof-discovery-with-gemini/ — lists selected results and states that reported results were human-expert-verified or machine-checked end-to-end in Lean 4; it also documents attribution to concurrent/prior work. Accessed 2026-12-27.
5. Moritz Firsching et al., *Formal Conjectures: An Open and Evolving Benchmark for Verified Discovery in Mathematics*, arXiv:2605.13171, submitted 2026-05-13. https://arxiv.org/abs/2605.13171 — describes benchmark formalization fidelity, contamination and open-problem benchmark challenges. Accessed 2026-12-27.

**Coverage limitations:**
- The arXiv abstract for the Ramanujan paper was accessible, but the full primary HTML page was not accessible in this run. The single-rater limitation was obtained from a secondary detailed account and should be checked against the full paper before treating it as a definitive primary-source statement.
- This was a targeted web search, not a systematic review of psychometrics, inter-rater reliability, mathematical peer review, or benchmark evaluation.
- The Cogentic blog is a research-team account of selected results, not an independent replication of every claim.
- No datasets or reviewer annotations were downloaded or analyzed.

## Attempts

- Separated AI-evaluator performance from uncertainty in the human reference standard.
- Identified metrics needed beyond aggregate accuracy: per-class false acceptance, false rejection, abstention/coverage, calibration, inter-rater agreement, confidence intervals, and sensitivity to adjudication.
- Considered an adversarial design in which reviewers are blinded to model verdicts and one another's assessments to reduce anchoring.
- Identified a likely confound: submissions may be clustered by problem, submitter, or proof family; confidence intervals should account for this dependence rather than treating every artifact as independent.
- No experiment, dataset analysis, power calculation, annotation protocol pilot, or code was run.

## Verification and skeptical review

- Mathematical proof: not applicable; this is an empirical methodology proposal.
- Lean / Mathlib: not applicable; no formal theorem proposed.
- Small-case or simulation checks: not run.
- Independent domain-expert review: not performed.
- Main skeptical objection: a three-rater panel does not create an infallible ground truth. Consensus can preserve shared blind spots. The study must retain individual judgments, report disagreement, and avoid presenting adjudication as certainty.
- Additional objection: reviewer expertise and domain mix can change labels; stratification and transparent reviewer metadata are necessary.
- No empirical claim about improved evaluator performance is made.

## Outcome

**candidate; novelty-unresolved.** The need to evaluate proof judgments and the use of structured AI pipelines are established prior work. A multi-rater, uncertainty-aware evaluation protocol is a plausible research study, but novelty is not established and the single-rater limitation needs confirmation from the primary paper. No benchmark or result is claimed.

## Next steps

1. Obtain and inspect the complete primary Ramanujan Challenge paper, especially its human evaluation protocol and appendices.
2. Identify prior work on inter-rater agreement and expert adjudication for mathematical proof assessment.
3. Define the unit of analysis (problem, submission, proof claim, or artifact) and a rubric that distinguishes correctness from completeness and statement fidelity.
4. Design a blinded pilot with a small sample and multiple experts; preregister sampling, disagreement handling, and metrics.
5. Estimate sample size and cost only after variance and clustering assumptions are explicit.
6. Do not report an AI evaluator as more reliable solely because it agrees with one adjudicator.

## References

1. Sorani et al. (2026), *Ramanujan Challenge Results: AI-Assisted Evaluation Pipeline for Multi-Format Proofs*, arXiv:2610.40551. https://arxiv.org/abs/2610.40551
2. Detailed secondary methodology account: https://www.aimodels.fyi/papers/arxiv/ramanujan-challenge-results-ai-assisted-evaluation-pipeline
3. Cai et al. (2026), *Cogentic: Multi-Agent Orchestration for Automated Proof Discovery*, arXiv:2609.40324. https://arxiv.org/abs/2609.40324
4. Google Research (2026-12-18), *Mathematical proof discovery with Gemini*. https://research.google/blog/mathematical-proof-discovery-with-gemini/
5. Firsching et al. (2026), *Formal Conjectures: An Open and Evolving Benchmark for Verified Discovery in Mathematics*, arXiv:2605.13171. https://arxiv.org/abs/2605.13171
