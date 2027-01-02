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


## Timestamped addendum — 2027-01-02 07:55:54 IST

### Fresh prior-art investigation

Exact web queries issued on 2027-01-02:
- "finite free Stam inequality" "degree three" Schubr 2026 p inequality
- "finite free Stam" "Hashemi" conjecture proof MSS interlacing theorem 4.5
- "Finite Free Stam Inequality" Srivastava proof 1stproof authors Garza Vargas Stier
- "Phi_n" finite free convolution Stam inequality p=2 proof
- Lean 4 Mathlib latest release January 2027 theorem proving benchmarks
- Lean Graph Search for Formal Theorem Proving

Sources opened/consulted:
1. Baran Hashemi, FlowBoost Reveals Phase Transitions and Spectral Structure in Finite Free Information Inequalities, arXiv:2604.11922, https://arxiv.org/abs/2604.11922 (opened 2027-01-02). The paper states the p-Stam conjecture for all n>=3 and 1<p<=2; reports computational evidence for p<=2 and adversarial searches for p>2; conjectures a p=2 critical exponent and non-Hermite/bimodal extremizer bifurcation for p<2. Its computations include degrees beyond four (the detailed root-configuration atlas discusses n=12 and n=20), but it does not establish the p<2 inequality as a theorem. Its conjectures and numerical observations are not proofs.
2. Scott Schubr, The finite free l^p Stam inequality in degree three, edition 1, DOI 10.5281/zenodo.25627295, https://research.luminaryoddities.org/LO-2026-0754/v/1/read (opened 2027-01-02). The abstract and introduction prove the conjecture for n=3 and all 1<p<=2, in a stronger inverse-square formulation, with interval arithmetic certification. It reports a high-precision search for n=4,5,6,8 but no proof for these degrees. It states the n=4 search found no counterexample; exact search setup is in the paper's numerical section.
3. Jorge Garza-Vargas, Nikhil Srivastava, Zachary Stier, Finite Free Information Inequalities, arXiv:2602.15822, https://arxiv.org/abs/2602.15822 (search result consulted 2027-01-02). This establishes the classical p=2 finite-free Stam inequality. It does not settle p<2.
4. Dietmar Wolz and Ingo Althofer, Proof of the Finite Free Stam Inequality, https://althofer.de/q4_proof11.pdf (search result consulted 2027-01-02). Its stated result is the p=2 inequality. It is not prior proof of the p<2 target.
5. Tural Gulmammadov, First Proof? Solutions to the First Proof Challenge Using Polya's How to Solve It Methodology, February 2026, https://www.turalgulmammadov.com/files/firstproof.pdf (opened 2027-01-02, especially pp. 30–33). This is an autonomous/AI-generated solution document claiming the p=2 inequality for all n. It is not treated as authoritative prior art or as an independently validated proof; the p=2 theorem is instead attributed to the mathematical literature above. No claim is made here about the correctness of every step in that document.
6. Yihan Xu et al., Lean Graph Search for Formal Theorem Proving, ICLR 2027 listing, https://web.cs.ucla.edu/~kwchang/bibliography/xu2027leangraphsearch/ (opened 2027-01-02). Relevant adjacent systems work: graph traversal over Mathlib forward dependencies improves retrieval recall and end-to-end prover pass rates in reported benchmarks. No new candidate was opened from this adjacent result today.

### Revised assessment and attempted reasoning

- The degree-four p<2 question is not a new conjecture: Hashemi (arXiv:2604.11922) already formulates the general n>=3 conjecture and reports computational evidence across degrees. Schubr's degree-three result is a rigorous partial resolution; degree-four numerical searches are evidence only.
- The p=2 case is established by Garza-Vargas–Srivastava–Stier. It must remain separate from 1<p<2.
- The precise remaining target is therefore: prove or refute Hashemi's p-Stam inequality for n=4 and 1<p<2, with the score vector and finite-free convolution defined in this dossier. The open status of this special case is not independently established by this search; classify as novelty-unresolved / unsolved-to-this-investigation, not likely-open or solved.
- The Hashemi paper's observed bimodal, non-matching extremizer geometry suggests that restricting a proof attempt to the Hermite diagonal or to matching pairs would be inadequate. This is a research heuristic from numerical optimization, not a theorem.
- No interval arithmetic, symbolic reduction, quartic parameterization, counterexample search, or Lean formalization was executed today. No numerical result was generated by this laboratory.
- The previously surfaced Gulmammadov p=2 solution was checked only as an AI-generated parallel exposition; it does not alter the established status of p=2 and does not settle the generalized p<2 problem.

### Verification and limitations

- Lean / Mathlib toolchain: unavailable in this run; compilation not run.
- Computational dependencies, random seeds, parameters, and data provenance: no new experiment executed; source-paper computations are not independently reproduced.
- Independent reviewer: not performed.
- Coverage: targeted arXiv/web search and full-text inspection of the two p-Stam papers; no exhaustive MathSciNet/zbMATH review, no complete bibliography chase, and no systematic search of all unpublished notes.
- No proof, counterexample, or discovery claim.

### Next actions
1. Inspect Hashemi's numerical methodology and Schubr's reproducibility archive side by side; establish exactly which degree-four root parameterizations and p values were tested.
2. Derive the centered quartic score vector and finite-free convolution in a small explicit coordinate system, preserving the full admissible simple-real-root domain.
3. Check whether the p-Stam deficit can be reduced to a low-dimensional extremal problem for n=4; do not assume matching inputs or Hermite-shaped roots.
4. Attempt interval arithmetic only after proving a valid compactification and treating root-collision boundaries.
5. Revisit Lean only after a tractable exact statement and suitable analytic infrastructure are identified.
