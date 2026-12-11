# SupportOps Copilot: Discovery

Client: ShopKart (fictional). All figures are reported estimates until measured.

## Problem
Agents switch between the ticketing tool, a legacy PHP order system, policy documents and sometimes a shipping tracker. They wait on other teams, and customers have received conflicting answers on damaged items.

## Baseline estimates
| Category | Tickets/day | Handling | Median resolution |
|---|---|---|---|
| Refund exceptions | ~120 | 18 min | 6 h |
| Damaged or missing items | ~90 | 16 min | 4 h |
| Delivery disputes | ~70 | 12 min | 3 h |

Searching: about 8-10 minutes per ticket. Internal waiting: 15-240 minutes.

## Scope (agreed)
Standard damaged-item claims only. A standard case is one the approved policy clearly resolves without exception authority.

**Condition: confirm this definition against 30-50 sampled tickets before building the copilot.** Synthetic data and the order API can proceed meanwhile. The sample checks feasibility, not the quality guardrail.

The copilot shows order facts, cites the active policy, lists required evidence, suggests a next step and drafts a reply.

Out of scope: exceptions, fraud or repeat claims, refunds, order changes, sending replies.

## Decision and escalation boundaries
The agent judges evidence, chooses refund, replacement or credit, and sends the reply.

| Situation | Route |
|---|---|
| Policy exception | Support lead |
| Suspected fraud or repeat claim | Trust & Safety |
| Unclear payment | Finance |
| Delivery or warehouse evidence | Fulfillment |
| Missing or conflicting policy | Support Operations |

## Data boundaries
- Read-only access to order, ticket and approved policy data.
- Never receives card numbers, CVV, passwords, payment secrets or API keys.
- Redact or tokenize names, addresses, phone numbers, emails, government IDs, fraud scores and dispute details.
- No refund or payment APIs, order changes or internal chat.
- Treat ticket text as untrusted and redact it before it reaches a model.
- External AI: synthetic or de-identified data only until Security and Legal approve.

## Metrics (proposed)
**Benefit:** median active search time per standard claim, at least 25% below the measured baseline, compared with agents not using the copilot.

**Guardrail:** share of sampled claims where the decision, evidence request or escalation breaks policy. Compare the pilot group's change with the comparison group's change, using blinded review where possible. L and U are the 95% one-sided bounds on that difference.

| Result | Action |
|---|---|
| U < +5 points and L <= 0 | May expand in stages |
| U < +5 and L > 0 | Hold; investigate |
| U >= +5 and L > 0 | Pause; fix and retest |
| U >= +5 and L <= 0 | Inconclusive; no expansion, one planned extension |

Sample size is provisional (about 470 reviews per group per period at a 5% error rate) and must account for agent-level clustering. The extension analysis must be planned in advance. Customer data exposed to the wrong person stops the pilot immediately.

**Maya's other starting targets (need baselines):** first response -20%, resolution -15%, search time -25%, cited recommendations 80% (we suggest 100%), substantial corrections at most 5%, adoption 70%, more than 4 in 5 surveyed agents finding work easier, no increase in unauthorized refunds or policy violations.

## Open questions
- Support Operations: which policy version is active, and which older examples are retired?
- IT: API endpoints, test environment and sanitized data?
- Security/Legal: which AI provider and data handling are allowed?
- Maya: who staffs quality reviews and approves any budget?
- Analyst: is the sample achievable at this claim volume?
