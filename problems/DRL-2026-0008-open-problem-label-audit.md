# DRL-2026-0008 — Independent Audit of Literature-Derived Open-Problem Labels

- **Stable ID:** DRL-2026-0008
- **Created:** 2026-12-23
- **Domain:** AI for mathematics, information retrieval, meta-science
- **Status:** partial-progress

## Question

For a system extracting conjectures from scholarly papers and labelling them apparently open, estimate statement fidelity, well-posedness, duplicate/equivalence rate, false-open rate, and adjudication uncertainty through blinded, stratified independent review.

“No resolution found in searched sources” must not be treated as equivalent to “the problem is open.”

## Motivation

The FAR pipeline (Zheng et al., arXiv:2608.16977) reports a large extraction and filtering funnel. Such counts do not independently establish that every retained item is correctly transcribed, non-duplicate, well-posed, or unresolved. Errors at this stage waste downstream reasoning and scarce expert-review effort.

## Prior art checked (2026-12-23)

- Query: `"The Problem Is the Problem" Find Attempt Recommend mathematical discovery FAR arXiv`
- Query: `AI for Auto-Research roadmap literature review citation completeness open problem verification benchmark`
- Query: `FAR conjecture extraction open problem verification expert review false positives`

Sources:
- Zheng et al., https://arxiv.org/abs/2608.16977
- AI for Auto-Research: Roadmap & User Guide, updated 2026-10-11: https://worldbench.github.io/awesome-ai-auto-research

## Proposed audit dimensions

1. Extraction fidelity to source text.
2. Mathematical well-posedness and missing assumptions.
3. Duplicate/equivalent statement detection.
4. False-open labels caused by missed prior resolutions.
5. Independent adjudicator disagreement.

Use stratified random sampling across age, subfield, statement type, and system confidence. Do not sample only high-scoring candidates. Report confidence intervals and inter-rater agreement; preserve unresolved cases rather than forcing binary labels.

## Verification and novelty

No audit data, annotations, or reliability estimates were generated. No Lean work is applicable or claimed. Novelty of this evaluation protocol is unresolved; related systematic-review and benchmark-audit literature needs deeper examination.

## Next actions

1. Draft an annotation handbook.
2. Define sampling strata and sample-size calculations.
3. Identify a public corpus with source texts and independently adjudicable resolved examples.
4. Compare against systematic-review quality-assurance and information-retrieval evaluation protocols.
