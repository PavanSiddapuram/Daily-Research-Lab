# DRL-2026-0002 — Privacy–sample–communication trade-offs for distribution-property proofs

- **Created:** 2026-12-20
- **Domain:** Theoretical computer science / property testing / differential privacy
- **Status:** novelty-unresolved
- **Source:** Canonne, Gentle, Polgar, Singh, ECCC TR26-363 (2026-12-07)
- **Primary source:** https://eccc.weizmann.ac.il/report/2026/363/

## Question

For a fixed distribution property over a finite universe, characterize achievable trade-offs among verifier and prover sample complexity, communication, interaction rounds, and ((arepsilon,delta))-differential privacy for the verifier and/or honest prover, under explicit completeness and soundness guarantees.

This is not yet a single theorem. A first formal instance must fix the property, privacy adjacency relation, protected party, and protocol model.

## Why it matters

Private interactive proofs could let a data-rich prover certify statistical claims to a data-poor verifier without exposing sensitive samples. The source paper says the area remains largely unexplored but already provides new algorithms and trade-off results.

## Evidence and prior art

- Search date: 2026-12-20.
- Queries: `A Study of Private Proofs of Proximity for Distribution Properties`; `private proofs proximity distribution properties sample communication shuffle model`; `ECCC TR26-363`.
- Consulted: ECCC TR26-363, ECCC distribution-testing keyword index, ECCC latest reports index, author announcement surfaced in search.
- Limitation: full paper and cited 2026 antecedents were not inspected; exact open questions are not yet extracted.

## Current progress

The broad topic was narrowed to a multi-resource trade-off question. No protocol, lower bound, proof, or experiment has been produced.

## Verification

Lean unavailable / not run. No proof claimed.

## Next actions

1. Read full TR26-363 and bibliography.
2. Extract precise upper/lower bounds and definitions.
3. Select one property and privacy model.
4. Check Du–Dwork–Tankala–Zhang (2026) and shuffle-model antecedents.
5. Attempt a finite-universe protocol or lower-bound analysis.
