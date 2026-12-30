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


## Timestamped addendum — 2026-12-30 07:59 IST

### New prior-art check

Exact public-web queries run on 2026-12-30:
- `AI mathematical proof verifier benchmark expert annotated proof trajectories inter-rater agreement 2026`
- `AdvancedMathBench VerifierBench 888 proof trajectories expert annotations`
- `ProofBench verifier natural language proof checking Lean checker limitation`
- `Autoform-Hard benchmark proof verification tasks 2026`

Sources consulted:
1. InternLM, **AdvancedMathBench** repository, https://github.com/InternLM/AdvancedMathBench (search result inspected 2026-12-30). Its overview reports ProverBench with 245 expert-reviewed problems and VerifierBench with 888 proof trajectories carrying full-chain expert annotations, including fatal/recoverable errors and explanations; it also describes meta-verification against expert annotations.
2. Vals AI, **ProofBench Leaderboard and Methodology**, https://www.vals.ai/benchmarks/proof_bench (updated 2026-12-03; inspected 2026-12-30). The page says ProofBench is archived and measures formally verified proof generation, not evaluation of an existing natural-language proof.
3. Vals AI, **Best AI for Math: Autoform-Hard and ProofBench Rankings**, https://www.vals.ai/content/best-ai-for-math (updated 2026-12-20 according to page; inspected 2026-12-30). It distinguishes task formats and explicitly notes that ProofBench/Autoform-Hard grade Lean output and do not test whether a model can check an existing proof, find mistakes, or provide feedback.
4. Baksys et al., **miniF2F-Dafny: LLM-Guided Mathematical Theorem Proving via Auto-Active Verification**, ICML 2026, https://proceedings.mlr.press/v306/baksys26a.html (page inspected 2026-12-30). This is adjacent proof-generation/auto-active-verification work, not evidence that the exact expert-label uncertainty question is solved.

### Revised assessment

The broad premise that expert-annotated proof-verification datasets are missing is false: AdvancedMathBench VerifierBench is direct prior art and substantially overlaps the proposed direction. The prior dossier should therefore not imply that multi-rater/expert-annotated proof-error evaluation is itself novel.

A narrower question remains unresolved: quantify *between-expert disagreement and reference-label uncertainty* (rather than only agreement of a model with expert annotations), and measure how model rankings / false-accept estimates change under alternative defensible adjudication rules. The repository overview does not provide enough methodological detail to determine whether VerifierBench already performs this analysis. Novelty remains **not established**.

Skeptical review:
- Expert annotations do not automatically imply multiple independent raters per artifact.
- "Full-chain annotations" and meta-verification do not, by themselves, establish inter-rater reliability or adjudication robustness.
- Conversely, absence of those details from a repository overview is not evidence they are absent from the full paper or dataset documentation.
- The study must first inspect the actual annotation schema, annotator counts, adjudication protocol, and per-item label provenance before claiming a gap.

No dataset was downloaded, no labels were analyzed, no experiment was run, and no benchmark claim was independently replicated. No Lean work is applicable to this empirical methodology question.

**Decision:** retain DRL-2026-0015 as a candidate but downgrade novelty confidence to **low / unresolved**. Next action: inspect AdvancedMathBench VerifierBench paper, data schema, and annotation protocol; abandon or reformulate the candidate if independent-rater provenance and disagreement analysis are already present.
