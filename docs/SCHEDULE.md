# Daily Research Schedule

## Recurring event

| Field | Value |
|---|---|
| Event | Daily Research Lab |
| Cadence | Every day |
| Scheduled time | Approximately 08:00 |
| Time zone | Asia/Kolkata (IST, UTC+05:30) |
| First scheduled run | 2026-12-16 |
| Candidate target | 2 per run |
| Required record | `research-log/YYYY-MM-DD.md` |

The recurring ChatGPT task is the scheduler. This file is the version-controlled schedule specification and audit reference; it does not itself execute jobs.

## Event logging contract

Every scheduled run must create or update that date's research log in this repository. The log must record:

1. Scheduled date and actual run timestamp (IST).
2. Whether the run executed, was skipped, or failed, and why.
3. Candidate problems investigated, with precise statements.
4. Prior-art searches: databases, exact queries, date searched, relevant sources, and coverage limitations.
5. Work attempted: proof ideas, reductions, calculations, code, and experiments.
6. Lean status: version, Mathlib revision, compilation result, or explicit `not available / not run`.
7. Outcome and confidence: known result, likely open (provisional), open status well-supported, solved, or novelty unresolved.
8. Next actions and references.

**No silent days:** if nothing substantive is found, record that fact and what was checked. Never invent candidate results to fill the target.

## Missed runs

Do not backdate fabricated work. When a missed run is noticed, record it as `missed` with the date it was discovered. Resume at the next scheduled event.

## Change control

Any change to cadence, local time, time zone, or candidate target must update this file and the recurring automation configuration. Record the change date and reason below.

## Schedule change history

| Date (IST) | Change |
|---|---|
| 2026-12-15 | Initial schedule documented: daily, approximately 08:00 IST, first run 2026-12-16. |
