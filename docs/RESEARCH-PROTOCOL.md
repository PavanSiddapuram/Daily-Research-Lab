# Research Protocol

## 1. Candidate selection

Prefer problems that are consequential, sharply stated, overlooked, and tractable enough for a meaningful attack. Avoid famous headline problems unless there is a specific, credible new angle. Seek cross-disciplinary translation gaps and neglected subfields.

A candidate should include:
- Definitions and assumptions.
- Exact question or conjecture.
- Why it matters.
- Known neighboring results.
- What would count as a solution or counterexample.

## 2. Prior-art review

Search appropriate sources rather than relying on one index. Depending on the field, consult arXiv, Google Scholar, OpenAlex, zbMATH Open, specialist journals, conference proceedings, dissertations, books, MathSciNet where accessible, and Lean/Mathlib or other formal libraries.

Record exact queries and sources. Check terminology variants, equivalent formulations, older names, and adjacent fields. Search results are evidence, not an exhaustive proof of nonexistence.

## 3. Mathematical attack

Try multiple independent strategies:
- Small cases and boundary cases.
- Computational enumeration and numerical experiments.
- Structural lemmas and invariants.
- Known theorem reductions.
- Contrapositive and extremal arguments.
- Counterexample search.
- Alternative equivalent formulations.

Separate exploratory evidence from proof.

## 4. Lean formalization

Use Lean 4 and Mathlib where appropriate. Pin toolchain and dependency revision. Avoid hiding difficult obligations behind unjustified axioms, `sorry`, or custom unsound shortcuts. A proof is machine-verified only after successful compilation in the recorded environment.

A Lean proof establishes the encoded proposition from the encoded assumptions; it does not independently validate whether those assumptions capture the intended real-world system.

## 5. Adversarial review

For each proposed proof:
- Check every quantifier, domain, edge case, and assumption.
- Search for circular reasoning and hidden use of the conclusion.
- Test small instances and attempt to construct counterexamples.
- Ask whether the statement is already a corollary of a known theorem.
- Seek an independent proof review where possible.

## 6. Result labels

Use exactly one principal status:
- `candidate`
- `prior-art-found`
- `likely-open-provisional`
- `open-status-well-supported`
- `novelty-unresolved`
- `partial-progress`
- `counterexample-found`
- `solved-proof-not-formalized`
- `solved-lean-verified`
- `abandoned`

Do not call a result new or solved merely because it is new to this project.
