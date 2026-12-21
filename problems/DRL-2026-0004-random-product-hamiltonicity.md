# DRL-2026-0004 — Hitting Time for Hamiltonicity in Random High-Dimensional Cartesian Products

- Domain: probabilistic combinatorics, graph theory
- Created: 2026-12-21
- Status: likely-open-provisional
- Primary source: Anna Geisler, *Cartesian products of high dimension are Hamiltonian*, arXiv:2612.28690 — https://arxiv.org/abs/2612.28690

## Candidate question

Let (H_1,\ldots,H_t) be connected regular graphs with (2\leq |V(H_i)|\leq m), for fixed (m), and (G=\square_{i=1}^{t}H_i). Reveal edges of (G) in uniformly random order. Let (\tau_2) be the first time minimum degree is at least two, and (\tau_H) the first time the graph is Hamiltonian.

Investigate whether (\tau_H=\tau_2) with probability tending to one in a precisely specified high-dimensional regime, uniformly over an appropriate family of base graphs. Exact quantifiers remain to be formalized.

## Motivation

Geisler proves Hamiltonicity for sufficiently high-dimensional Cartesian products of connected regular bounded-order graphs, using cycle factors and iterative cycle merging. Section 4 explicitly conjectures the hitting-time equality for random processes on high-dimensional regular product graphs and cites the hypercube special case as known.

## Search record — 2026-12-21

Queries:
- `"Cartesian products of high dimension are Hamiltonian" Geisler 2026`
- `"hitting time" Hamilton cycle minimum degree two random subgraphs hypercube`
- `"Perfect matching in product graphs and in their random subgraphs" Diskin Geisler`
- `"Hamiltonicity of random subgraphs of the hypercube" hitting time`

Consulted:
- https://arxiv.org/abs/2612.28690
- https://arxiv.org/abs/2404.14020
- Condon, Díaz, Girao, Kühn and Osthus, *Hamiltonicity of random subgraphs of the hypercube*, SODA 2021 (cited by Geisler).

Coverage remains incomplete; full-text review of cited works and broader prior-art search are needed.

## Proposed attack

Fix process and asymptotic regime; analyze obstructions at the minimum-degree-two hitting time; adapt expansion/resilience estimates; test cycle-merging under random edge deletion; compare with hypercube case.

Adversarial concerns: parity, bipartition, bottlenecks, nonuniform base families, and the difference between deterministic Hamiltonicity and random-subgraph Hamiltonicity.

## Verification and next steps

No proof, Lean formalization, computation or counterexample search. Open status is provisional because the source states the conjecture but broad prior-art review is incomplete. Read cited papers, formalize uniform quantifiers, investigate small base families computationally, and develop an expansion/robust cycle-merging strategy.
