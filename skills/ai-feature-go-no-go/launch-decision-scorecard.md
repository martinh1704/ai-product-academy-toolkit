# Launch decision scorecard

**Feature/version:** [ ] · **Decision owner:** [ ] · **Date:** [ ]

## Launch gates (set thresholds BEFORE reviewing results)
| Gate | Threshold / policy | Observed evidence, sample and uncertainty | Pass? | Owner |
|---|---|---|---|---|
| Primary task success | [ ] | [ ] | [ ] | [ ] |
| Severe or critical failures | [ ] | [ ] | [ ] | [ ] |
| Important user segments | [ ] | [ ] | [ ] | [ ] |
| Tool/action permissions | [ ] | [ ] | [ ] | [ ] |
| Failure fallback / handoff | [ ] | [ ] | [ ] | [ ] |
| Privacy and security checks | [ ] | [ ] | [ ] | [ ] |
| Production monitoring + rollback | [ ] | [ ] | [ ] | [ ] |
| P95 response latency (end-to-end) | [ ] | [ ] | [ ] | [ ] |
| Cost per successful task | [ ] | [ ] | [ ] | [ ] |

If a latency or cost measurement is missing, write **UNKNOWN**; do not estimate. An unknown or failed latency/cost gate rules out an unconditional go.

## Quality versus cost trade-off
| Configuration | Task success | P95 latency | Cost per successful task | Meets all gates? | Notes |
|---|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

Cost savings never justify falling below a quality, safety or fairness gate.

Reference: [evaluation scorecard](../../templates/evaluation-scorecard.md), [minimum viable quality](../../templates/minimum-viable-quality.md), [risk matrix](../../templates/hallucination-risk-matrix.md).

## Failure disposition
| Failure category | Impact and affected users | Evidence / frequency from representative set | Decision: acceptable / guardrail / blocker | Owner | Proof needed / due date |
|---|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

## Release decision
- [ ] **Go**: All agreed gates satisfied; residual risk accepted by accountable owners.
- [ ] **Conditional go**: Specific mitigations must be implemented **and verified** before release; otherwise no-go.
- [ ] **Limited pilot**: Tight scope, consent/oversight, monitoring, halt criteria and review date.
- [ ] **No-go**: Blocker, insufficient evidence or missing safeguards.

**Reasoning / known limitations:** [ ]

**Guardrails and verification owners:** [ ]

**Monitoring metrics, trigger thresholds and rollback owner:** [ ]

**Approver(s) and next review:** [ ]

A sample of 20 worst outputs cannot establish a production failure rate. Avoid a single aggregate metric as the sole launch criterion.
