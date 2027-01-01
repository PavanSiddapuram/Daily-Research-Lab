# DRL-2026-0016 — Semantic fidelity of AI-generated formalizations

- **Created:** 2026-12-31 (Asia/Kolkata)
- **Domain:** Formal methods, mathematical knowledge representation, AI-assisted theorem proving
- **Status:** candidate; novelty-unresolved
- **Stable question ID:** DRL-2026-0016

## Precise research question

Given an informal theorem statement and proof in a source paper, together with an AI-generated Lean 4 formalization, how can we measure whether the formal declaration preserves the mathematical meaning of the source rather than merely compiling?

The audit must compare:
1. Objects and domains (including finite/infinite, real/complex, algebraic/analytic assumptions).
2. Quantifier scope and order.
3. Hypotheses, side conditions, regularity and non-degeneracy assumptions.
4. Conclusion strength, direction, and exceptional cases.
5. Definitions and notation expanded or specialized by the formalization.
6. Dependencies on imported declarations, especially unproved axioms or megatheorems.
7. Source version and theorem correspondence.

The output should be a claim-level discrepancy record and reproducible fidelity profile, not a single opaque score. Kernel acceptance is one necessary property of a Lean proof term; it does not establish that the formal statement is equivalent to the source theorem.

## Motivation and overlooked angle

Google DeepMind's Formal Papers repository explicitly warns that AI-generated formalizations may misstate, oversimplify, specialize, or diverge from informal mathematics even when proofs compile without unresolved placeholders. It also documents megatheorem declarations backed by private Lean axioms. Such declarations can be legitimate placeholders for known results, but their dependency must be visible when interpreting downstream theorems.

This creates a practical trust gap for large-scale paper-to-Lean corpora: a successful kernel check certifies a proof of the encoded proposition, not the proposition's fidelity to the cited paper.

## Prior-art investigation

**Date searched:** 2026-12-31 (Asia/Kolkata)

**Exact queries:**
- "formalization fidelity" autoformalization theorem statement semantic alignment proof assistant benchmark
- site:github.com/google-deepmind/formal-papers "megatheorem" "status.axioms"
- "AI-generated Lean formalization" statement fidelity informal theorem mismatch evaluation
- "Hundreds of Times the Energy for Fewer Theorems" energy ATP LLM benchmark reproducibility
- "Formal Papers" PaperLib 25000 formalized papers Lean 4 statement mismatch

**Sources consulted:**

1. Google DeepMind, **Formal Papers & PaperLib**, https://github.com/google-deepmind/formal-papers — explicitly warns that kernel-checked AI formalizations may diverge from informal mathematics; explains megatheorem axioms, transitive dependencies, source-version caveats, and discrepancy reporting. Accessed 2026-12-31.
2. Google DeepMind, **formal-papers-2026**, https://github.com/google-deepmind/formal-papers-2026 — 2026 shard of standalone Lean formalizations; inspected repository overview. Accessed 2026-12-31.
3. Christoph Benzmüller, **Hundreds of Times the Energy for Fewer Theorems: LLM Provers vs. Automated Theorem Provers in Computational Metaphysics**, arXiv:2612.42654v2, https://arxiv.org/abs/2612.42654 — full paper inspected. It reports a cross-system benchmark of 294 theorems and 45 non-theorems, parallel Isabelle/HOL, Lean 4 and TPTP THF encodings, per-run energy time series, archived raw data (~0.9 GB) at https://doi.org/10.5281/zenodo.24530339, and reproducibility scripts. Its focus is prover performance/energy, not source-paper semantic fidelity. Accessed 2026-12-31.
4. Yixuan Sun, **The word problem for the S combinator is decidable**, arXiv:2612.37850, https://arxiv.org/abs/2612.37850 — rechecked as a prior research track; Theorem 1.1 states termination and correctness of the decision procedure, formalized in Lean 4. Accessed 2026-12-31.

**Coverage limitations:**
- Targeted search, not a systematic review of autoformalization evaluation, formal specification equivalence, or mathematical peer review.
- Formal Papers establishes that maintainers expect fidelity errors; it does not quantify their prevalence.
- No paper-level sample, annotations, or formalization metadata were downloaded or analyzed.
- The energy benchmark is adjacent methodological work; its conclusions are specific to its benchmark families, systems, and hardware protocol.

## Attempts and reasoning

- Separated Lean kernel acceptance of a proof for a formal declaration from equivalence or faithful implication between that declaration and the informal source theorem.
- Identified a minimum audit vector covering domains, quantifiers, hypotheses, definitions, conclusion strength, dependencies, and source version.
- Identified megatheorem-backed axioms as a distinct dependency status: they are not kernel-proved mathematical results merely because downstream declarations compile.
- Considered a single fidelity score, but rejected it initially: a weighted score can conceal a fatal mismatch in one hypothesis or quantifier. Prefer a typed discrepancy taxonomy and claim-level evidence first.
- No formal equivalence algorithm, annotation rubric, sample, code, or experiment was produced.

## Verification and skeptical review

- Mathematical proof: not applicable; this is a methodology and evaluation question.
- Lean / Mathlib: no formal theorem proposed; no Lean compilation attempted.
- Small-case checks and counterexample tests: not run.
- Independent review: not performed.
- Skeptical objection: source statements may be informal, ambiguous, or rely on conventions spread across a paper. Reviewers may disagree about the correct formal reading. Preserve ambiguity and competing interpretations rather than forcing a binary fidelity label.
- Additional objection: theorem statement equivalence alone does not verify proof exposition, citation attribution, or whether imported axioms faithfully correspond to cited prior results.

## Outcome

**candidate; novelty-unresolved.** The source-to-formalization fidelity problem is directly acknowledged by Formal Papers, so the broad problem is known. Whether a reproducible, claim-level audit protocol with explicit semantic discrepancy classes and axiom-dependency tracing adds a novel research contribution is not established. No formalization has been audited and no mismatch rate is claimed.

## Next steps

1. Inspect the Formal Papers formalization metadata schema and discrepancy templates in the relevant period repository.
2. Select a small, permissively licensed sample with source papers and formalized statements.
3. Define a blinded dual-review rubric with adjudication and preserved disagreement.
4. Separate statement fidelity, proof validity, axiom/dependency transparency, and version fidelity.
5. Compare the audit protocol with existing autoformalization benchmarks and formal specification equivalence work.
6. Only after a human-reviewed pilot, estimate discrepancy prevalence or evaluator performance.
7. Do not file public discrepancy issues or modify upstream formalizations without source-level evidence and human review.

## References

- Google DeepMind, Formal Papers & PaperLib: https://github.com/google-deepmind/formal-papers
- Google DeepMind, Formal Papers 2026: https://github.com/google-deepmind/formal-papers-2026
- Benzmüller (2026), arXiv:2612.42654: https://arxiv.org/abs/2612.42654
- Benzmüller (2026), benchmark data: https://doi.org/10.5281/zenodo.24530339
- Sun (2026), arXiv:2612.37850: https://arxiv.org/abs/2612.37850


## Timestamped addendum — 2027-01-01 07:59 IST

A fresh literature search materially changed the prior-art assessment.

Exact queries:
- `Lean 4 autoformalization semantic fidelity benchmark formalization statement correctness paper theorem alignment 2026`
- `"semantic fidelity" Lean formalization benchmark statement alignment project-level evaluation 2026`
- `"formalization fidelity" autoformalization theorem statement semantic alignment proof assistant benchmark`

New sources consulted:
1. Manik & Ge, *Auditing AI-Assisted Mathematical Formalization with Lean 4: A Case Study of Autonomy, Assisted Recovery, and Semantic Fidelity*, arXiv:2612.27579 (2026-10-06), https://arxiv.org/abs/2612.27579. Reports an artifact-centered case study, separate autonomy/fidelity assessments, 25 items, and reviewer-sensitivity analysis.
2. Shen et al., *MechAlign: Evaluating Semantic Alignment at the Project Level in Mathematical Formalization*, arXiv:2610.35269 (2026-10-26), https://arxiv.org/abs/2610.35269. Introduces dependency-aware project-level alignment review using LeanTrace; reports review of 201 results from 173 projects and a 501-instance LeanReviewBench.
3. Qiu et al., *LeanReviewBench: Semantic Alignment Review in Mathematical Lean Projects*, arXiv:2611.30361 (2026-11-23), https://arxiv.org/abs/2611.30361. Reports 197 versioned inputs from 18 projects, with human-reviewed aligned/misaligned labels and historical pairs.
4. Kim, Han & Hwang, *Benchmarking Testing in Automated Theorem Proving*, ACL 2026, https://aclanthology.org/2026.acl-industry.150/. Uses successor-theorem compilation as a semantic test; reports 2,206 problems across five Lean repositories.
5. Zhang et al., *Beyond Compilation: Evaluating Faithful Natural-Language-to-Lean Statement Formalization*, arXiv:2606.31002 (2026-06-30), https://arxiv.org/abs/2606.31002. Reports a 400-entry benchmark and a substantial compilation-versus-faithfulness gap.
6. Poiroux et al., *Reliable Evaluation and Benchmarks for Statement Autoformalization*, EMNLP 2025, https://aclanthology.org/2025.emnlp-main.907/. Introduces BEq+, ProofNet# and RLM25.

Assessment: the broad question in this dossier is clearly established prior art, not a novel contribution. The previous candidate should be downgraded from `candidate; novelty-unresolved` to `prior-art-found; broad novelty not supported`. A narrower extension (for example, longitudinal source-version drift or evaluator calibration under project evolution) remains only a possible question; no novelty claim is made until the existing methods and datasets are compared in depth.

No benchmark was downloaded, no code or Lean was run, no independent replication was performed, and no new empirical result was produced. Next action: compare methods, annotation schemas, version histories and failure taxonomies across the above works; retire the broad candidate if no defensible gap remains.
