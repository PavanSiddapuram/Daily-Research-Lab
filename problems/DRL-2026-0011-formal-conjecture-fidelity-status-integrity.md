# DRL-2026-0011 — Fidelity and status integrity in formal conjecture benchmarks

- **Created:** 2026-12-25 (Asia/Kolkata)
- **Domain:** Formal mathematics, benchmark science, research methodology
- **Status:** novelty-unresolved
- **Stable question ID:** DRL-2026-0011

## Precise research question

For an evolving corpus of informal research conjectures paired with Lean declarations, can we define and measure a benchmark-level *fidelity and status-integrity risk* that detects when (a) the Lean declaration does not faithfully encode the source problem, (b) an item marked open has already been resolved in the literature, or (c) benchmark exposure invalidates a claimed zero-contamination evaluation?

A possible record-level audit tuple is:

`(source_statement, formal_statement, assumptions, status_evidence, exposure_history)`.

The task is to determine which checks can be automated soundly, which require expert adjudication, and how to report uncertainty without collapsing distinct error classes.

## Motivation

The Formal Conjectures benchmark paper reports a taxonomy of formalization defects (translation, underspecified, source) and 291 fixed cases; it also states that a kernel-accepted proof may settle a misformalized statement and therefore triggers manual fidelity inspection. Its 2026 paper describes 2,615 statements, including 1,029 open conjectures and 836 solved problems. This makes fidelity and status provenance central to the validity of discovery evaluations, not peripheral metadata.

## Prior-art investigation

**Date searched:** 2026-12-25 (Asia/Kolkata)

**Exact queries:**
- `Formal Conjectures Lean benchmark formalization fidelity taxonomy translation underspecified source 291 fixed cases`
- `Formal Conjectures benchmark open conjecture status provenance contamination frozen evaluation subset`
- `Lean formalized conjecture statement audit source fidelity solved status literature review`

**Sources consulted:**
1. Firsching et al., *Formal Conjectures: An Open and Evolving Benchmark for Verified Discovery in Mathematics*, arXiv:2605.13171, 2026-05-13. https://arxiv.org/abs/2605.13171 — benchmark design, leakage motivation, kernel acceptance criterion, formalization review methodology and stated defect taxonomy. Accessed 2026-12-25.
2. Google DeepMind Formal Conjectures repository, AGENTS.md. https://github.com/google-deepmind/formal-conjectures/blob/main/AGENTS.md — repository policy distinguishes open conjectures from solved statements and explicitly warns against adding solved items in specified folders. Accessed 2026-12-25.
3. Google DeepMind Formal Conjectures repository README. https://github.com/google-deepmind/formal-conjectures — notes that subtle inaccuracies can arise between formal statements and intended mathematical meaning. Accessed 2026-12-25.

**Coverage and limitations:** Search covered the primary benchmark paper and its active repository guidance. It did not exhaustively review all theorem benchmark datasets, all formalization audit papers, or the complete history of every conjecture. Search results do not establish that this research question is novel.

## Attempts and analysis

- Separated three axes: formal statement fidelity, informal mathematical status, and benchmark contamination/exposure. They should not be represented by one Boolean `open` field.
- Proposed a claim-level audit record that retains the original source statement, formal declaration, assumptions, source/version evidence, status history, and exposure history.
- Adversarial cases to test: omitted hypotheses; stronger/weaker formal statements; hidden typeclass assumptions; equivalent reformulations; a conjecture solved after corpus freeze; and proof discovery that targets a misformalized declaration.
- No dataset was downloaded, no corpus statistics were computed, and no automated audit was run. These are design-level analyses only.

## Verification

- Small-case checks: not run.
- Counterexample tests: not run.
- Independent expert review: not performed.
- Lean version / Mathlib revision: not run; no Lean runtime invoked.
- Formal proof: none.

## Outcome

**novelty-unresolved.** Existing work already directly addresses formalization defects and open-problem benchmark design. Our proposed separation of fidelity, status provenance, and exposure history is a potentially useful engineering specification, not a demonstrated new scientific contribution.

## Next steps

1. Inspect the paper's appendix and repository schemas for the exact 291-case taxonomy and audit procedure.
2. Compare with Erdős problem database status fields and frozen benchmark protocols.
3. Build a small manually adjudicated test set only after defining annotation criteria.
4. Measure inter-annotator agreement and false-open / false-closed rates before claiming benchmark quality improvements.
