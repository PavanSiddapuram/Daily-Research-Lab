# Research Data Model

This document defines the minimum portable schema for the Unified Discovery Engine. It is a conceptual contract, not a claim that a database implementation already exists.

## Research question

Required fields:
- `id`: stable identifier, e.g. `DRL-YYYY-NNNN`.
- `title`
- `statement`: precise question with definitions and assumptions.
- `domains`
- `motivation`
- `status`
- `created_at`, `updated_at`
- `prior_art_reviews`
- `hypotheses`
- `artifacts`
- `review_history`
- `next_actions`

## Claim

Required fields:
- `id`
- `claim_text`
- `claim_type`: established_fact / conjecture / inference / simulation_result / observation / theorem.
- `assumptions`
- `source_refs`
- `evidence_refs`
- `confidence_rationale`
- `review_status`

## Source reference

Required fields:
- `id`
- `title`
- `authors`
- `publication_or_repository`
- `date`
- `doi_or_url`
- `version`
- `accessed_at`
- `relevant_location`
- `supports_or_contradicts`

## Proof artifact

Required fields:
- `id`
- `question_id`
- `statement`
- `proof_text`
- `formalization_path`
- `lean_version`
- `mathlib_revision`
- `compile_status`
- `axioms_and_assumptions`
- `reviewer_findings`

## Experiment

Required fields:
- `id`
- `question_id`
- `hypothesis`
- `protocol`
- `code_commit`
- `environment`
- `data_refs`
- `parameters`
- `random_seeds`
- `outputs`
- `uncertainty_analysis`
- `reproducibility_status`
- `limitations`

## Decision record

Required fields:
- `id`
- `question_id`
- `decision`: continue / revise / reject / escalate / publish_candidate.
- `rationale`
- `evidence_considered`
- `reviewers`
- `timestamp`

## Provenance invariants

1. Every important claim must link to at least one source or explicitly say it is an original hypothesis.
2. Every reported computation must link to code, environment, inputs, and outputs.
3. Every proof status must distinguish human review from formal compilation.
4. Every experimental observation must link to protocol and measurement context.
5. Status changes must be recorded as history, not silently overwritten.
6. A research log is an event record; a research dossier is the durable record of a question. Do not confuse the two.
