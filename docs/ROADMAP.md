# Research Strategy and Long-Term Roadmap

## Strategic objective

Build a unified discovery engine that moves from unknowns to precise questions, from questions to rigorously tested knowledge, and from validated knowledge to engineering opportunities.

The goal is not maximum agent count, paper count, or conjecture volume. The goal is a growing body of trustworthy, reproducible, useful discoveries.

## Strategy: narrow wedge, expanding capability

Do not attempt to automate all of science at once. Establish a reliable research loop in domains where claims can be checked cheaply, then expand toward empirical and physical science.

### Phase 0 — Research discipline and infrastructure (0–3 months)

Deliver:
- Stable daily research execution and repository audit trail.
- Structured problem and discovery dossiers.
- Prior-art review templates and citation provenance.
- Lean 4/Mathlib environment pinned to a reproducible toolchain.
- Small computational experiment harness.
- Independent adversarial review checklist.
- Baseline evaluation set of known theorems, known counterexamples, and literature questions.

Exit criteria:
- Every run has an auditable record, including failures.
- No result is marked solved without a complete proof and review.
- Lean status is reproducible.
- Experiments can be rerun from recorded instructions.

### Phase 1 — Research copilot with measurable reliability (3–9 months)

Deliver:
- Domain-specific retrieval pipelines for mathematics, theoretical CS, and selected physics topics.
- Candidate generation from literature gaps and cross-paper contradictions.
- Claim-level citation checking.
- Proof exploration and counterexample generation.
- Reproducible notebooks and benchmark harness.
- Human-reviewed research dossiers.

Exit criteria:
- Candidate quality is measured against expert-reviewed examples.
- Citation support and retrieval errors are tracked.
- Generated proof attempts are routinely challenged.
- The system can reproduce selected published results.

### Phase 2 — Knowledge graph and cross-domain discovery (9–18 months)

Deliver:
- Provenance-aware graph of papers, definitions, theorems, models, datasets, and experiments.
- Hybrid lexical, semantic, and graph retrieval.
- Cross-domain hypothesis generation with explicit reasoning chains.
- Research portfolio tracking dependencies and opportunity clusters.
- Duplicate detection and equivalent-problem matching.

Exit criteria:
- The graph produces useful, human-confirmed connections not found by simple keyword search.
- Every connection can be traced to evidence.
- Researchers can navigate from an application problem to underlying models and mathematical questions.

### Phase 3 — Closed-loop computational science (18–30 months)

Deliver:
- Sandboxed execution agents.
- Automated parameter sweeps and experiment planning.
- Symbolic/numerical comparison.
- Statistical uncertainty and sensitivity analysis.
- Reproducible simulation pipelines.
- Automated failure analysis and follow-up hypothesis generation.

Exit criteria:
- Selected published computational results can be independently reproduced.
- The system can generate testable predictions and distinguish confirmation from falsification.
- Experiment costs and resource usage are measurable.

### Phase 4 — Experimental integration (30–48 months)

Deliver:
- Interfaces to selected instruments, robotic platforms, or external labs.
- Calibration and protocol registries.
- Human approval and safety gates.
- Experimental design, execution monitoring, and replication tracking.
- Comparison between theoretical predictions and real measurements.

Exit criteria:
- At least one narrowly scoped experimental workflow is safe, repeatable, and independently validated.
- Failed experiments are preserved as first-class evidence.
- Hardware actions are permissioned and auditable.

### Phase 5 — Discovery-to-engineering platform (48 months onward)

Deliver:
- Opportunity dossiers linking validated discoveries to prototypes.
- Engineering feasibility, safety, cost, and scaling analysis.
- Partnerships with universities, labs, and industry.
- Reusable workflows for selected verticals such as materials, manufacturing, energy, or scientific instrumentation.

Exit criteria:
- At least one validated research result informs a working prototype or a demonstrable engineering improvement.
- Independent parties can reproduce the result and assess its practical value.

Timelines are planning hypotheses, not promises. Advance phases based on evidence and capability, not calendar pressure.

## Initial domain strategy

Use three complementary tracks:

1. **Formalizable mathematics and theoretical computer science:** strongest early environment for exact statements, counterexamples, and proof checking.
2. **Computational and statistical physics:** enables model exploration, numerical tests, and comparison with established results.
3. **Applied interdisciplinary problems:** choose narrowly scoped questions where data or experiments can realistically validate predictions.

Rotate domains without forcing every daily cycle to cover all fields. Select candidates based on quality and opportunity, not quota alone.

## Research opportunity scoring

Use a transparent rubric, with each dimension scored 1–5:

- Significance: would resolving this change understanding or capability?
- Tractability: is there a plausible path to progress?
- Novelty evidence: is there a documented gap after targeted search?
- Testability: can claims be falsified or checked?
- Leverage: could the result unlock several follow-on questions?
- Cost: what compute, data, expertise, or laboratory resources are needed?

Do not hide uncertainty inside one composite score. Show the individual dimensions and rationale. Low prior-art confidence should trigger more literature work, not inflated novelty claims.

## Evaluation metrics

### Scientific integrity
- Fraction of claims with traceable sources.
- Citation support accuracy.
- Rate of known results incorrectly labeled novel.
- Proof review findings and defect rate.
- Lean compilation success and unresolved placeholder count.

### Research productivity
- Candidate-to-dossier conversion.
- Dossiers with meaningful partial progress.
- Counterexamples and useful negative results.
- Independently reviewed discoveries.
- Reproduced published results.

### Experimental quality
- Prediction calibration.
- Replication success.
- Measurement uncertainty and protocol completeness.
- Simulation-to-experiment agreement.
- Rate of informative falsifications.

### Engineering impact
- Validated prototypes.
- Measurable performance improvement.
- Cost and scalability evidence.
- Independent adoption or replication.

Do not use raw paper count, number of agents, or number of generated conjectures as primary success metrics.

## Governance and publication

- Maintain a human-reviewed novelty and publication gate.
- Respect data licenses, privacy, research ethics, and intellectual property.
- Preserve negative results and failed approaches.
- Disclose AI assistance and computational methods where relevant.
- Never publish fabricated experiments or unsupported priority claims.
- Seek domain-expert review for high-impact claims.

## First 90 days: concrete execution

### Weeks 1–2
- Define research object schema and status vocabulary.
- Set up Lean 4 + Mathlib and record a pinned environment.
- Select a small benchmark set.
- Test GitHub logging and automation reliability.

### Weeks 3–4
- Build literature search and source capture workflow.
- Create problem dossier templates.
- Add citation verification and duplicate/equivalence checks.

### Weeks 5–8
- Build reproducible Python experiment runner.
- Add counterexample search and property-based testing.
- Add independent skeptic/reviewer workflow.
- Reproduce at least one known published result.

### Weeks 9–12
- Run a focused pilot in one formal domain and one computational domain.
- Evaluate failure modes and scientific quality.
- Publish a transparent internal evaluation report.
- Choose the next domain based on observed strengths and weaknesses.

## Immediate next milestone

A dependable research loop with:
- One stable research ID per candidate.
- One complete prior-art record.
- One reproducible proof or experiment workspace.
- One adversarial review.
- One dated GitHub record.
- One explicit decision: continue, revise, reject, or escalate.

This is the foundation on which every more ambitious capability depends.
