# DRL-2026-0013 — Degree-four finite-free l^p Stam inequality

- **Created:** 2026-12-26 (Asia/Kolkata)
- **Domain:** Classical analysis, finite free probability, information inequalities
- **Status:** likely-open-provisional; novelty-unresolved
- **Stable question ID:** DRL-2026-0013

## Precise research question

For a monic real-rooted polynomial f of degree n with simple roots a_1,...,a_n, define score coordinates

s_i(f) = sum_{j != i} 1/(a_i-a_j)

and finite-free l^p Fisher information

Phi_{n,p}(f) = sum_i |s_i(f)|^p.

Let boxplus_n be the finite free additive convolution of Marcus, Spielman and Srivastava. The Hashemi conjecture, as quoted in the sources below, asks for superadditivity of

Phi_{n,p}(f boxplus_n g)^(-1/(p-1))

relative to Phi_{n,p}(f)^(-1/(p-1)) + Phi_{n,p}(g)^(-1/(p-1)), for n >= 3 and 1 < p <= 2, under the source paper's admissibility and normalization conventions.

The immediate next case is n=4: establish or refute the inequality for all admissible pairs f,g and all 1 < p <= 2, or establish a rigorously justified subrange/structural class.

## Motivation

A paper submitted 2026-12-25 proves the conjecture for degree three in a stronger stated form and proves the degree-two inequality with a sharp p-range. Its research-details page explicitly says degrees four and higher remain open in that paper's scope. It reports high-precision counterexample searches at degrees 3, 4, 5, 6 and 8 without finding a counterexample. Degree four is the smallest unresolved dimension after the new degree-three result.

## Prior-art investigation

**Date searched:** 2026-12-26 (Asia/Kolkata)

**Exact queries:**
- "The finite free l^p Stam inequality in degree three" Scott Schubr
- "Hashemi" "finite free" "Fisher information" conjecture 5.2
- "finite free Stam inequality" degree four counterexample
- "finite free additive convolution" l^p Fisher information n=4

**Sources consulted:**
1. Scott Schubr, *The finite free l^p Stam inequality in degree three*, public edition submitted 2026-12-25, DOI 10.5281/zenodo.25627295. https://research.luminaryoddities.org/LO-2026-0754/v/1 — abstract states degree-three result, degree-two result, interval-arithmetic certification, and high-precision searches at selected degrees. Accessed 2026-12-26.
2. Schubr, research-details and reproduction record. https://research.luminaryoddities.org/LO-2026-0754 — states scope: Conjecture 5.2 of Hashemi proved in degree three for all p in (1,2], degree-two inequality, degrees four and higher remain open; includes package/PDF hashes. Accessed 2026-12-26.
3. Baran Hashemi, *FlowBoost Reveals Phase Transitions and Spectral Structure in Finite Free Information Inequalities*, arXiv:2604.11922, 2026-04-13. https://arxiv.org/abs/2604.11922 — original generalized inequality and conjectural framework. Accessed 2026-12-26.

**Coverage limitations:** Targeted search, not an exhaustive review of finite free probability, all references, later versions or independent work. The new paper is a public preprint/archive edition, not peer-reviewed evidence in this run. Its numerical search was not reproduced by this laboratory.

## Attempts

- Isolated n=4 as the smallest next case not covered by the new degree-three result.
- Treated the reported n=4 numerical search as evidence against easy counterexamples, not proof.
- No parameter reduction, symbolic calculation, interval arithmetic, numerical optimization, counterexample search or code execution was performed.
- No Lean formalization was attempted.

## Verification

- Small-case checks: not run.
- Counterexample search: not run by this laboratory.
- Independent reviewer: not performed.
- Lean / Mathlib: not run.
- Compilation: not run.
- Mathematical proof: none.

## Outcome

**likely-open-provisional; novelty-unresolved.** The source explicitly reports degrees four and higher as remaining open in its scope, but this laboratory has not independently established open status. No theorem, counterexample or new bound is claimed.

## Next steps

1. Retrieve and inspect the complete Hashemi and Schubr source packages; verify exact hypotheses and normalizations.
2. Derive a degree-four parameterization modulo translation and scaling only if justified.
3. Reproduce the reported degree-four numerical search with documented precision, parameterization and independent code.
4. Consider interval arithmetic only after a compact domain and rigorous error bounds are established.
5. Search subsequent literature and equivalent formulations before any novelty claim.


## Timestamped addendum — 2026-12-27 08:04 IST

A fresh public-web search was performed on 2026-12-27 for:
- "finite free l^p Stam inequality" degree 4 after December 25 2026
- "finite free Stam inequality" degree four counterexample
- "finite free additive convolution" l^p Fisher information n=4

The search surfaced the same Schubr public edition (submitted 2026-12-25; DOI 10.5281/zenodo.25627295), whose scope statement says degrees four and higher remain open. No newer degree-four result was found in this targeted search. This is not an exhaustive literature review and does not independently establish open status. The reported numerical search at n=4 remains the paper author's result; this laboratory did not reproduce it.

No new proof, counterexample, numerical computation, interval certificate, or Lean build was produced. Status remains `likely-open-provisional; novelty-unresolved`. Next action remains exact source-package inspection followed by a reproducible degree-four search only after parameterization and assumptions are verified.

Source rechecked: https://research.luminaryoddities.org/LO-2026-0754 (accessed 2026-12-27).


## Corrective addendum — 2026-12-28 08:04 IST

A targeted literature recheck found an important distinction that the original dossier and 2026-12-26/27 summaries did not state clearly enough. The ordinary finite-free Stam inequality is the p=2 case and is already proved for every degree n in prior 2026 work. The February 2026 Yale/Cowles First Proof solutions document also states the all-degree theorem. Thus it would be incorrect to describe the ordinary p=2 finite-free Stam inequality at degree four as open.

The December 25, 2026 Schubr preprint concerns a broader ell^p score/Fisher-information inequality. It explicitly identifies p=2 with the already-known classical Stam inequality, proves the conjectured range 1<p<=2 for n=3 (and a degree-two case), and says degrees four and higher remain open in the scope of that preprint. Its stronger degree-three statement is superadditivity of Psi_p(f)=||s(f)||_p^{-2}; equivalently, since Phi_{n,p}=||s||_p^p, Psi_p=Phi_{n,p}^{-2/p}. The general conjectured power is Phi_{n,p}^{-1/(p-1)}. These exponents coincide at p=2 but not generally for p<2.

**Corrected precise target:** For n=4 and 1<p<2, establish or refute the Schubr/Hashemi generalized inequality under the exact admissibility and normalization conventions in Hashemi Conjecture 5.2 and Schubr LO-2026-0754/v1. Do not include p=2 as an open case.

**Exact queries searched 2026-12-28:**
- "The finite free l^p Stam inequality in degree three" Schubr p 1 2 degree four
- "Hashemi" "Conjecture 5.2" finite free l^p Stam inequality
- "Proof of the Finite Free Stam Inequality" Wolz Althofer theorem all degrees 2026
- finite free Stam inequality generalized p Fisher information polynomial score conjecture

**Sources consulted:**
1. Scott Schubr, The finite free l^p Stam inequality in degree three, public edition v1, submitted 2026-12-25, DOI 10.5281/zenodo.25627295. https://research.luminaryoddities.org/LO-2026-0754 and https://research.luminaryoddities.org/LO-2026-0754/v/1/read. Accessed 2026-12-28.
2. Jorge Garza-Vargas, Nikhil Srivastava, Zachary Stier, Finite Free Information Inequalities, arXiv:2602.15822, submitted 2026-02-17. https://arxiv.org/abs/2602.15822. Accessed 2026-12-28.
3. First Proof solutions and comments, Cowles Foundation Discussion Paper 2511, 2026-02-14. https://cowles.yale.edu/sites/default/files/2026-04/d2511.pdf. Accessed 2026-12-28.
4. Dietmar Wolz and Ingo Althofer, Proof of the Finite Free Stam Inequality, 2026-02-10. https://althofer.de/q4_proof11.pdf. Accessed 2026-12-28.

**Skeptical correction:** A high-precision numerical search at n=4 is not a proof, and the absence of a result in one preprint is not a global proof of openness. The generalized p<2 case remains likely-open-provisional; novelty-unresolved pending broader literature review. The p=2 case is established prior work, not a candidate discovery.

No numerical experiment, interval arithmetic, Lean formalization, compilation, or new proof was performed by this laboratory on 2026-12-28. Next action: inspect Hashemi's exact Conjecture 5.2 and Schubr's source package, then formulate the n=4, 1<p<2 target without exponent or hypothesis ambiguity.
