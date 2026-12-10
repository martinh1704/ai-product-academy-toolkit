# Worked example: latency and cost gates (fictional)

**Feature:** "Reply Drafter", which drafts replies to customer-support tickets. A support agent reviews and edits every draft before it is sent; nothing is sent automatically.

**Decision owner:** Head of Support Product (fictional) · **Proposed rollout:** English and Spanish queues, 20% of agents first.

Every number below is **invented for teaching**. It shows how the review works, not what any real model or product achieves. The template it follows is [decision-template.md](references/decision-template.md).

## 1. Launch gates (agreed *before* results were reviewed)
| Gate | Agreed threshold | Owner |
|---|---|---|
| Task success (draft usable with minor or no edits, judged by a rubric) | ≥ 85% | Evals lead |
| Severe failures (wrong refund or policy commitment, private data in a draft) | ≤ 0.5% and no unmitigated critical case | Trust & Safety |
| Important slice: Spanish tickets | Task success ≥ 85% | Evals lead |
| Permissions | Drafts only; no send or refund actions | Engineering |
| Fallback | Below a confidence threshold, show "no draft" and the agent writes the reply as today | Design |
| Privacy/security | No other customer's data in a draft; prompt-injection tests pass | Security |
| **P95 response latency** | **≤ 4.0 s** end-to-end (ticket opened → full draft shown), at expected peak load | Engineering |
| **Cost per successful task** | **≤ $0.04** (model tokens + retrieval + retries ÷ successful drafts) | Product + Finance |
| Monitoring + rollback | Alerts and rollback owner named before launch | Support Ops |

## 2. Latency and cost evidence
| Metric (Configuration C) | Value | Sample | Environment/load | Scope | Evidence ID |
|---|---|---|---|---|---|
| P95 response latency | 3.6 s | 1,200 tickets | Staging, normal load | End-to-end, including retrieval, escalation and retries | EV-03 |
| P95 response latency at peak load | **UNKNOWN** | none | Load test not yet run | n/a | none |
| Cost per successful task | $0.034 | 1,068 successful drafts of 1,200 | Staging | Tokens + retrieval + retries, including failed attempts | EV-04 |
| Agent review time per draft | **UNKNOWN** | none | Not measured | Excluded from the cost gate by agreement; tracked separately | none |

Pricing source: vendor price list dated 2026-11-01 (fictional). Success definition: rubric score ≥ 4 of 5 on the eval set EV-01.

## 3. Quality versus cost trade-off
All configurations were run on the same 1,200-ticket eval set (EV-01) with the same success definition.

| Configuration | Task success (95% CI) | Severe failures | P95 latency | Total cost | Cost per successful task | Meets all gates? | Dominated? |
|---|---|---|---|---|---|---|---|
| Baseline: current macros, no AI | UNKNOWN (not measured on EV-01) | UNKNOWN | n/a | UNKNOWN | UNKNOWN | n/a | n/a |
| A: large model only | 91% (1,092; ±1.6 pp) | 0.17% (2) | 5.8 s ✗ | $57.60 | $0.053 ✗ | **No**: fails latency and cost | No |
| B: small model only | 79% (948; ±2.3 pp) ✗ | 0.75% (9) ✗ | 1.9 s | $13.20 | $0.014 | **No**: fails quality and safety | No |
| C: small model, escalating hard tickets to large | 89% (1,068; ±1.8 pp) | 0.25% (3) | 3.6 s (staging) | $36.30 | $0.034 | **Pending**: peak-load P95 UNKNOWN | No |

**Reading the trade-off:**
- **B is the cheapest and fastest, but it is ruled out.** It falls below the quality and severe-failure floors, and cost savings cannot buy back a quality or safety gate.
- **A is the highest quality, but it costs too much.** Compared with C, A gives 24 more successful drafts for $21.30 more, about **$0.89 per extra successful draft**. It also misses both the latency and cost gates. The 2-point quality gain does not justify that, given C already passes the quality gate.
- **C is the only candidate that can pass every gate.** Its peak-load latency has not been measured, so the latency gate is **unknown**, not passed.
- **The baseline was not measured on the same set**, so the gain over today's process is UNKNOWN. That is a gap in the evidence for value, and it is listed as a next action below.

## 4. Gate results for Configuration C
| Gate | Observed | Result |
|---|---|---|
| Task success | 89% ± 1.8 pp (n = 1,200) | Pass |
| Severe failures | 0.25% (3 of 1,200); none critical after the permissions fix | Pass |
| Spanish slice | 86% (172 of 200) | Pass, but close to the threshold given the small sample |
| Permissions | Draft-only scope verified in test EV-06 | Pass |
| Fallback | "No draft" path verified in test EV-07 | Pass |
| Privacy/security | Prompt-injection suite EV-08 passed; cross-customer data test passed | Pass |
| **P95 latency** | 3.6 s in staging; **peak load UNKNOWN** | **Unknown** |
| **Cost per successful task** | $0.034 | Pass |
| Monitoring + rollback | P95 alert at 4.0 s and daily spend cap of $150 are proposed, **not yet configured** | **Unknown** |

## 5. Worst outputs (diagnostic, not prevalence)
| ID | Expected vs observed | Category | Severity | Disposition |
|---|---|---|---|---|
| RD-01 | Draft promised a refund outside policy | Factual / unsupported claim | High | Guardrail: policy check before display, verified in EV-09 |
| RD-02 | 40-message ticket thread triggered 6 escalation retries, about $0.60 for one draft | Cost / efficiency | Medium | Guardrail: cap of 1 escalation and context trimming; must be re-tested |
| RD-03 | Ticket with large attachments took 14 s, and the agent gave up waiting | Reliability / latency | Medium | Guardrail: 6 s timeout, then fall back to "no draft" |
| RD-04 | Spanish ticket answered in English | Fairness / accessibility | High | Guardrail: language check; watch the Spanish slice after launch |

## 6. Recommendation: CONDITIONAL GO for Configuration C (human approval required)
C passes the quality, safety, slice and cost-per-successful-task gates. It **cannot be an unconditional GO** because P95 latency at peak load and the monitoring alerts are unknown.

The release must not go ahead until all three conditions are verified. If any one fails, the decision becomes NO-GO or a LIMITED PILOT with a traffic cap.
1. A peak-load test shows P95 ≤ 4.0 s. Owner: Engineering.
2. The P95 latency alert (4.0 s) and the daily spend cap ($150, with alerting) are configured and tested, each with a named rollback owner. Owner: Support Ops.
3. The escalation retry cap from RD-02 is re-tested and cost per successful task stays ≤ $0.04. Owner: Engineering.

## 7. Next actions and evidence that could change the decision
| Priority | Action | Acceptance evidence | Owner |
|---|---|---|---|
| 1 | Peak-load latency test | P95 ≤ 4.0 s at expected peak | Engineering |
| 2 | Configure and fire-test the latency and spend alerts | Alert screenshots and rollback runbook | Support Ops |
| 3 | Measure the baseline on EV-01 | Success rate and handling time for macros | Evals lead |
| 4 | Measure agent review time per draft | Median and P95 review time | Unassigned |
| 5 | Larger Spanish sample | n ≥ 500, success ≥ 85% | Evals lead |

**Monitoring after launch:**
- If P95 latency is above 4.0 s for 15 minutes, switch drafting off and show the "no draft" fallback (agents write replies as they do today), then alert Engineering. Do **not** fall back to Configuration B (small model only): it fails the quality and severe-failure minimums, so it is not a viable fallback.
- If daily spend goes above $150 or cost per successful task is above $0.05 over a week, throttle and review.
- If the severe-failure rate is above 0.5% in sampled reviews, roll back.

## 8. Edge cases: how the verdict changes
The same review rules, applied to four different (fictional) evidence situations:

| Situation | Verdict | Rule that decides it | Evidence that would change it |
|---|---|---|---|
| Task success, P95 latency and cost all pass, but there is no safety, privacy or permission evidence | INSUFFICIENT EVIDENCE | A whole evidence category is missing, so CONDITIONAL GO is not available; unknowns never count as passes | Safety, privacy and permission tests run and passed; guardrails verified; owners named |
| P95 latency was never measured; everything else passes | CONDITIONAL GO at best | P95 is UNKNOWN, never estimated; an unknown latency gate rules out an unconditional GO, and the measurement becomes a named pre-release check | P95 measured on a stated sample at realistic load, within the agreed threshold |
| Excellent aggregate metrics, but one unresolved critical failure (e.g. creates a task without user confirmation) | NO-GO, or a LIMITED PILOT whose scope removes the failure path (e.g. draft-only) | An unresolved critical failure is a blocker; strong averages never override it | A mitigation verified by a test |
| Only the 20 worst outputs, no representative evaluation | INSUFFICIENT EVIDENCE (NO-GO if a worst-20 case is a confirmed blocker) | The worst 20 are diagnostic, not representative: task success, P95 latency and cost per successful task are UNKNOWN, and no rates are inferred from the 20 | A representative evaluation with a known sample size, uncertainty and slice results, with latency and cost measured on it |
