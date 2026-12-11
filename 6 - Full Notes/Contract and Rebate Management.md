2026-12-11

Tags: [[3 - Tags/business domain|business domain]]

# Contract and Rebate Management

## Core Idea
Channel incentives can reduce a purchase price upfront or provide a conditional payment after a qualifying sale. A contract specifies eligibility, timing and commercial terms; the relevant transaction must be linked to those terms.

## Mechanism
| Incentive | Timing | Example |
|---|---|---|
| Front-end discount | At purchase | List price 1000, invoice price 900 |
| Back-end rebate | After qualifying activity | Purchase at 1000, later claim 100 |

A bid may denote a negotiated contract-backed purchase, while run rate denotes ordinary purchases in some businesses; terminology and eligibility vary. A master agreement may group several child contracts. Parent identifiers alone may not determine the exact applicable terms.

## Example: unintended stacking
If a unit purchased at 900 later receives a 100 rebate intended only for full-price units, net cost becomes 800 rather than the intended 900. For 100 units the unintended additional incentive totals 10,000. Some agreements intentionally permit stacking, so eligibility must come from the actual terms rather than a blanket prohibition.

## Financial Control Design
```text
Resale claim -> Identify purchase -> Resolve agreement
             -> Check eligibility -> Approve / reject / review
```
Validate effective dates, eligible products and partners, quantities, currency, prior claims and allowed combinations. Preserve the original evidence and reason for each decision. Missing contract identifiers should trigger resolution or review, not automatic rejection or approval.

## Trade-offs
Strict validation reduces leakage but may block valid claims when source data is incomplete. Separate deterministic eligibility from uncertain entity matching. Idempotent claim handling prevents duplicate payments on retries.

## Related Concepts
- [[Channel Sales and Distribution]]
- [[Entity Resolution and Transaction Traceability]]

# References
- Generalized learning from a user-provided professional presentation (December 2026 ingestion; original internal material intentionally not stored). Examples and broader design guidance are educational synthesis, not company-specific policy.
