# DRL-2026-0012 — Independent checking and statement binding for large Lean proof exports

- **Created:** 2026-12-25 (Asia/Kolkata)
- **Domain:** Proof assistant foundations, formal verification, reproducible computing
- **Status:** novelty-unresolved
- **Stable question ID:** DRL-2026-0012

## Precise research question

For a large Lean proof development, how can an independent verifier establish that (1) exported proof declarations are accepted by an independently run checker, (2) the checked declarations are bound to the exact intended challenge statements and permitted axioms, and (3) the verification record is reproducible across isolated machines and toolchain versions?

The immediate engineering target is a verification manifest binding source commit, Lean/Mathlib versions, challenge statement hashes, exported declaration hashes, axiom policy, checker identities/versions, environment details, and per-check outcomes.

## Motivation

Large AI-generated proof repositories can contain millions of lines and many dependencies. A successful build alone does not demonstrate that a top-level theorem is exactly the theorem intended by an independently specified challenge. Independent checking and statement comparison reduce reliance on the build process and the proof-producing system.

## Prior-art investigation

**Date searched:** 2026-12-25 (Asia/Kolkata)

**Exact queries:**
- `Lean proof export independent checkers comparator challenge statement axioms reproducibility`
- `OpenAI BSD Lean exports 48 checks independent machines December 24 2026`
- `Anthropic Fermat Last Theorem Lean independent kernel lean4lean comparator verification`
- `Lean4Lean metatheory soundness executable typechecker independent verification`

**Sources consulted:**
1. Andrew Sutherland, *Lean exports of OpenAI’s proofs of weak BSD and related results*, page updated 2026-12-24 04:33 UTC. https://math.mit.edu/~drew/openai-bsd/ — reports 48/48 checks across six challenges, repeated on fresh isolated machines in different AWS zones; describes challenge statement comparison and permitted axioms. Accessed 2026-12-25.
2. Andrew Sutherland, *Verification files for Anthropic's Lean proof of Fermat's Last Theorem*, page updated 2026-12-14 12:38 UTC. https://math.mit.edu/~drew/flt/ — documents builds on two machines, axiom checks, kernel replay, lean4lean and multiple independent checkers, and comparison against separately compiled challenge statements. Accessed 2026-12-25.
3. Lean4Lean project overview, WITS 2026 presentation description. https://www.youtube.com/watch?v=wo_C1eLJ9_4 — describes an executable Lean typechecker and work on formalizing metatheory; the presentation summary also notes that the soundness proof is not yet formalized. Accessed 2026-12-25.
4. *The Shape of Math To Come*, ICM 2026 proceedings. https://epubs.siam.org/doi/full/10.1137/25M1806764 — background on proof assistants, kernel checking and the role of formal proof verification. Accessed 2026-12-25.

**Coverage and limitations:** Focused on two substantial public proof-verification case studies and Lean4Lean background. This is not a complete survey of proof-carrying code, proof export formats, proof checker diversity, or formal metatheory. The reported check results are those of the cited verifier author; our laboratory did not rerun them.

## Attempts and analysis

- Identified the key distinction between build success, kernel acceptance, exact challenge-statement binding, axiom-policy compliance, and independent replay.
- Proposed a machine-readable verification manifest with immutable source and statement hashes and explicit checker provenance.
- Adversarial failure modes: challenge file changed after build; proof export checked against a non-identical statement; extra axioms hidden through dependencies; checker/version mismatch; unrecorded environment mutation; and a successful build being misreported as independent verification.
- No proof exports were downloaded or executed. No checker was run.

## Verification

- Lean runtime: not invoked.
- Lean version / Mathlib revision: not applicable to this run; cited projects have their own pinned environments.
- Compilation: not run.
- Independent checking: not performed by this research run.
- New theorem: none.

## Outcome

**novelty-unresolved.** The component techniques and the two cited case studies already demonstrate much of the proposed workflow. The manifest specification may be a useful implementation task, but no new formal verification method or theorem has been established.

## Next steps

1. Compare the BSD and FLT verification manifests and exported proof protocols in detail.
2. Specify a minimal signed/checksummed verification record.
3. Determine whether existing comparator and export tools already cover each proposed invariant.
4. Only implement a wrapper if a concrete gap remains; validate it against a deliberately altered challenge statement and a known-good export.
