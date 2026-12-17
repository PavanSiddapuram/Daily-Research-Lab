# Unified Discovery Engine — Reference Architecture

## Vision

Build a continuously improving research system that discovers important questions, develops rigorous answers, tests predictions against computation and experiment, and translates validated knowledge into useful capabilities.

The system is not an autonomous claim generator. It is an evidence-driven research workflow with explicit uncertainty, provenance, reproducibility, and human oversight.

## Operating loop

```text
Observe knowledge + evidence + unmet needs
                  |
                  v
       Discover research opportunities
                  |
                  v
       Formulate precise questions
                  |
                  v
       Review prior art and assumptions
                  |
                  v
       Reason / derive / prove / refute
                  |
                  v
       Formal verification where suitable
                  |
                  v
       Simulate and run reproducible tests
                  |
                  v
       Design physical or empirical experiments
                  |
                  v
       Validate, replicate, or reject
                  |
                  v
       Translate validated findings into engineering
                  |
                  v
       Update the knowledge graph and generate
       the next questions from the new evidence
                  |
                  +---------------------> loop
```

The loop is not strictly linear. Experimental anomalies can create new theory questions; counterexamples can refine conjectures; engineering constraints can expose missing science.

## Architectural principles

1. **Evidence before confidence:** every claim links to sources, assumptions, data, code, or proof artifacts.
2. **Separation of epistemic states:** distinguish established knowledge, hypotheses, conjectures, simulation results, experimental observations, and verified theorems.
3. **Reproducibility by default:** version data, code, parameters, dependencies, toolchains, and experiment environments.
4. **Independent criticism:** a dedicated reviewer attempts to falsify each important result.
5. **Human authority for consequential actions:** humans approve external experiments, spending, publication, deployment, and safety-sensitive work.
6. **Open interfaces:** modules can be replaced without rewriting the entire platform.
7. **No forced breakthroughs:** a valid negative result or a carefully documented dead end is better than an invented discovery.
8. **Progressive autonomy:** automate retrieval and routine computation first; increase autonomy only after measuring reliability.

## Six core subsystems

### 1. Discovery intelligence

Responsibilities:
- Map literature, open datasets, known conjectures, theorem libraries, and unresolved empirical findings.
- Detect contradictions, missing assumptions, unexplained residuals, untested regimes, and terminology mismatches.
- Generate candidate questions from cross-domain connections.
- Rank candidates by significance, tractability, evidence of novelty, resource cost, and ability to falsify.

Outputs:
- Research opportunity cards.
- Explicit hypotheses and alternative explanations.
- Candidate rankings with reasons and uncertainty.
- Links to prior-art evidence.

### 2. Scientific knowledge graph

Represent research as a provenance-aware graph.

Core node types:
- Paper, author, dataset, theorem, conjecture, definition, model, algorithm, experiment, observation, material, device, and application.

Core edge types:
- supports, contradicts, generalizes, specializes, depends-on, formalizes, reproduces, tests, derives-from, and potentially-enables.

Every extracted claim should store:
- Exact source and location.
- Author/date/version.
- Extraction method and confidence.
- Relevant assumptions.
- Status and review history.

Use hybrid retrieval: keyword search, metadata filters, semantic/vector retrieval, and graph traversal. Never treat vector similarity as proof of a scientific relationship.

### 3. Reasoning and formal verification

Use specialized roles rather than one undifferentiated agent:
- Domain researcher: frames and investigates the question.
- Literature analyst: maps prior art and equivalent formulations.
- Derivation agent: develops mathematical arguments.
- Formalization agent: encodes suitable statements in Lean 4/Mathlib.
- Computational analyst: explores examples, edge cases, and counterexamples.
- Skeptic: independently attacks assumptions and reasoning.
- Synthesis editor: prepares a traceable research dossier.

Lean is one verification layer, not a universal verifier. Record Lean version, Mathlib revision, imported axioms, and compilation result. Never claim a proof is verified if it contains unresolved placeholders or uses unjustified assumptions.

### 4. Computational discovery and simulation

Provide isolated, reproducible execution environments for:
- Symbolic mathematics.
- Numerical analysis.
- Statistical inference.
- Optimization.
- Graph and network experiments.
- Physical and engineering simulations.
- Machine learning experiments.

Each run records source commit, environment, dependency lock, parameters, random seeds, input-data hashes, outputs, and limitations. Use resource limits and sandboxing for untrusted code.

Computational evidence can reveal patterns and counterexamples. It does not prove an unbounded mathematical statement unless the checked domain is finite and exhaustively covered by a sound procedure.

### 5. Experimental science

Connect software to instruments, robotics, and laboratory workflows only through controlled interfaces.

Required stages:
1. Prediction and preregistered success criteria.
2. Safety and feasibility review.
3. Human approval where physical, financial, or safety impact exists.
4. Instrument calibration and protocol versioning.
5. Execution with complete sensor and environmental logs.
6. Replication and uncertainty analysis.
7. Comparison with predictions, including failed outcomes.

A simulation is not an experiment. A single experiment is not necessarily a replicated result.

### 6. Engineering translation

For validated findings, create an opportunity dossier:
- Capability enabled.
- Evidence maturity.
- Technical feasibility and dependencies.
- Prototype and test plan.
- Safety, regulatory, and environmental considerations.
- Cost and scaling constraints.
- Measurable acceptance criteria.

Do not equate theoretical possibility with practical or economic feasibility.

## Shared platform services

- **Orchestrator:** schedules workflows, tracks state, retries transient failures, and records failures.
- **Research registry:** stable IDs for questions, claims, proofs, datasets, experiments, and discoveries.
- **Evidence store:** immutable source snapshots or durable references, checksums, and provenance.
- **Artifact store:** code, Lean projects, datasets, simulation outputs, and experiment records.
- **Evaluation service:** benchmark suites for retrieval, citation accuracy, proof validity, prediction quality, and reproducibility.
- **Observability:** cost, latency, tool failures, completion rates, and quality metrics.
- **Access and safety controls:** secrets management, sandboxing, permissions, human approvals, and audit logs.

## Canonical research object

Every research question receives a stable ID and a dossier containing:
- Title and precise question.
- Domain, subdomains, and definitions.
- Motivation and expected significance.
- Known results and prior-art search history.
- Hypotheses and alternative explanations.
- Proof attempts, counterexamples, and derivations.
- Code, datasets, simulations, and experiment links.
- Formal verification status.
- Evidence maturity and novelty confidence.
- Independent review findings.
- Next actions and decision history.

## Epistemic status model

Use explicit labels:
- `candidate`
- `prior-art-found`
- `likely-open-provisional`
- `novelty-unresolved`
- `partial-progress`
- `counterexample-found`
- `mathematically-proved`
- `lean-verified`
- `computationally-supported`
- `experimentally-observed`
- `independently-replicated`
- `engineering-validated`
- `abandoned`

These labels are not interchangeable. In particular, mathematical proof, Lean compilation, simulation, experimental observation, and independent replication establish different things.

## Human oversight gates

Human approval is required before:
- Running experiments that can cause physical harm or damage.
- Spending money or consuming scarce laboratory resources.
- Accessing sensitive or restricted datasets.
- Publishing or submitting scientific claims as original.
- Deploying a discovered system into consequential use.
- Changing research priorities with significant resource implications.

## Initial implementation boundaries

Start with a text-and-code research lab. Do not begin by building a giant multi-agent platform or connecting physical laboratory hardware.

First deliver:
1. A reliable daily research workflow.
2. Structured problem dossiers and provenance.
3. Literature retrieval and citation checks.
4. Reproducible computational experiments.
5. Lean formalization and compilation where appropriate.
6. Adversarial review and explicit evidence statuses.

Only add knowledge graph infrastructure, complex agent orchestration, and physical experimentation when real workflow bottlenecks justify them.
