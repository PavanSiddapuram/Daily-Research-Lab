# DRL-2027-0001 — Degree-four finite-free $\ell^p$ Stam inequality

- **Created:** 2027-01-01 (Asia/Kolkata)
- **Domain:** Finite free probability, real-rooted polynomials, inequalities
- **Status:** novelty-unresolved; theorem not proved
- **Stable ID:** DRL-2027-0001
- **Prior related track:** DRL-2026-0013 (referenced in prior daily report; canonical file path was not located during this run)

## Precise question

For a monic real-rooted polynomial f of degree n with simple roots a_1,...,a_n, define the score coordinates

s_i(f) = sum_{j != i} 1/(a_i-a_j),

and Phi_{n,p}(f) = sum_i |s_i(f)|^p.

For the finite-free additive convolution ⊞_n, investigate whether, for n=4 and 1<p<2,

Phi_{4,p}(f ⊞_4 g)^(-1/(p-1))
>= Phi_{4,p}(f)^(-1/(p-1)) + Phi_{4,p}(g)^(-1/(p-1))

holds for all admissible monic real-rooted degree-four f,g with simple roots, with any necessary treatment of convolution outputs whose roots are not simple made explicit.

This is a research target, not an established theorem. The p=2 case is a distinct established finite-free Stam inequality and must not be conflated with the p<2 claim.

## Why it matters

The inequality is a finite-dimensional analogue of Stam-type Fisher-information inequalities. Degree four is the first degree beyond the recently reported degree-three proof. A proof or counterexample could clarify whether the degree-three mechanism generalizes or whether a genuinely new obstruction appears.

## Prior-art investigation

**Search date:** 2027-01-01 (Asia/Kolkata)

**Exact queries sent:**
- `"degree four" "finite free" "Stam inequality" proof p`
- `"n=4" "finite free" "l^p Stam" inequality`
- `finite free l^p Stam inequality degree four counterexample`
- `finite free p-Stam inequality n=4 1<p<2`

**Sources consulted:**

1. Scott Schubr, *The finite free l^p Stam inequality in degree three*, edition 1, submitted 2026-12-25, DOI 10.5281/zenodo.25627295. Full text: https://research.luminaryoddities.org/LO-2026-0754/v/1/read . The abstract states a proof for n=3, a stronger inverse-square form, an n=2 result, monotonicity of Phi under convolution for p>=1, and a high-precision search for counterexamples at n=3,4,5,6,8 that found none. The n=4 search is numerical evidence only, not a proof. Accessed 2027-01-01.
2. Dietmar Wolz and Ingo Althofer, *Proof of the Finite Free Stam Inequality*, 2026-02-10, https://althofer.de/q4_proof11.pdf . The surfaced statement concerns the classical p=2 finite-free Stam inequality. It is relevant prior art for p=2 but does not establish the p<2 target. Accessed 2027-01-01.
3. Yixuan Sun, *The word problem for the S combinator*, arXiv:2612.37850, was not used as mathematical prior art for this inequality; it remains a separate computational/theoretical-CS research track.

**Coverage and limitations:**
- Search was targeted web search, not a systematic review of finite-free probability, Fisher-information inequalities, or all versions of the Hashemi conjecture.
- No MathSciNet, zbMATH, arXiv API, or specialist database exhaustive search was completed.
- Schubr reports numerical tests at degree four, but the underlying code and parameter coverage were not independently reproduced.
- No claim is made that the n=4, p<2 case is formally open. Current status is unsolved-to-this-investigation; novelty/open status remains provisional.

## Attempts and reasoning

- Separated the p=2 established case from the generalized p<2 conjecture.
- Identified n=4, 1<p<2 as the first degree beyond the reported n=3 proof.
- The source's degree-four high-precision search found no counterexample in its tested search, which is not evidence for a universal inequality.
- No symbolic reduction, proof attempt, interval certificate, counterexample search, or independent computation was performed in this run.
- No Lean formalization was attempted because the definitions and analytic obligations would first need to be made precise in a suitable Mathlib environment.

## Verification and skeptical review

- Mathematical proof: none.
- Lean version / Mathlib revision: not available / not run in this run.
- Computational support: only the source paper's reported numerical search; not independently reproduced.
- Counterexample: none found by this laboratory.
- Independent review: not performed.
- Key skeptical checks required: verify the domain of p and admissibility assumptions; check scaling and translation invariance; analyze degeneracies when convolution has repeated roots; distinguish the claimed exponent from stronger variants; independently reproduce the source's search before treating its negative result as evidence.

## Outcome

**novelty-unresolved; not solved.** The n=3 theorem and p=2 theorem are prior results. The degree-four numerical search reported by Schubr is not a proof. The target remains a plausible follow-up, but this run does not establish that it is open or novel.

## Next actions

1. Retrieve and verify Schubr's reproducibility archive and exact parameterization for degree-four searches.
2. Derive an explicit low-dimensional parameterization of centered quartics and their finite-free convolution.
3. Check whether the inequality can be reduced to a compact optimization problem for fixed p.
4. Search specialist finite-free probability literature for degree-four reductions or equivalent formulations.
5. Attempt interval arithmetic only after deriving a sound compact domain and boundary treatment.
6. If an analytic proof emerges, independently check all degeneracies and seek Lean formalization only where the mathematical statement is representable and useful.

## References

- Schubr (2026), DOI 10.5281/zenodo.25627295: https://doi.org/10.5281/zenodo.25627295
- Schubr full text: https://research.luminaryoddities.org/LO-2026-0754/v/1/read
- Wolz & Althofer (2026), *Proof of the Finite Free Stam Inequality*: https://althofer.de/q4_proof11.pdf
