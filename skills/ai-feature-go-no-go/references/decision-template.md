# AI launch review

Feature/version | Scope | Date | Decision owner

## Recommendation
GO / CONDITIONAL GO / LIMITED PILOT / NO-GO / INSUFFICIENT EVIDENCE

Rationale, confidence and limitations. Human approval required.

CONDITIONAL GO only for specific, bounded checks; a missing evidence category (safety, privacy, permissions, representative eval) means INSUFFICIENT EVIDENCE. An unresolved critical failure means NO-GO (or a pilot whose scope removes it), whatever the aggregate metrics.

## Evidence inventory
| Evidence ID | Source/version | Sample/slice | Limitations |
|---|---|---|---|

## Gates
| Gate | Agreed threshold | Observed result and uncertainty | Pass/fail/unknown | Owner |
|---|---|---|---|---|
| P95 response latency | | | | |
| Cost per successful task | | | | |

Include value, task success, severe failures, important slices, permissions, fallback, privacy/security, monitoring/rollback; add cost and latency as appropriate. P95 response latency and cost per successful task are required rows: if a threshold is not agreed, write "proposed – unapproved"; if no measurement exists, write UNKNOWN. Never fill in estimated values.

## Latency and cost evidence
| Metric | Value (or UNKNOWN) | Sample size | Environment/load | Scope of measurement | Slice differences | Evidence ID |
|---|---|---|---|---|---|---|
| P95 response latency | | | | e.g. end-to-end incl. retrieval, tools, retries | | |
| Cost per successful task | | | | total cost of all attempts ÷ successful tasks | | |

Pricing source and date: [ ] · Success definition and eval used: [ ] · Cost components included (tokens, tools/retrieval, retries, human review): [ ]

## Quality versus cost trade-off
| Configuration | Task success (± uncertainty) | Severe failures | P95 latency | Cost per successful task | Meets all gates? | Dominated? | Notes |
|---|---|---|---|---|---|---|---|

Use the same eval set and success definition for every row; mark missing cells UNKNOWN. State the marginal cost of extra quality between options and the recommended configuration. Never trade below a quality, safety or fairness gate to meet cost or latency.

## Worst-output review
| ID | Expected vs observed | Failure category | Severity | Slice | Detectability/recovery | Mitigation/test | Disposition |
|---|---|---|---|---|---|---|---|

Disposition: acceptable / verified guardrail / blocker / unknown.

Unresolved critical = blocker.

## Next actions
| Priority | Action/test | Acceptance evidence | Owner | Due date |
|---|---|---|---|---|

## Rollout and accountability
Scope, oversight, monitoring metrics, stop/rollback triggers, rollback owner, residual risk, approvals and next review. Mark unknowns explicitly.

Latency and cost monitoring: P95 latency alert threshold and action, cost ceiling / spend anomaly alert and action (throttle, route, roll back), and owner for each, or UNKNOWN.
