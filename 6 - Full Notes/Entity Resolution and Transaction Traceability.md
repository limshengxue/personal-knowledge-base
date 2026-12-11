2026-12-11

Tags: [[3 - Tags/business domain|business domain]]

# Entity Resolution and Transaction Traceability

## Core Idea
Entity resolution associates records representing the same real-world entity or transaction across datasets. Transaction traceability reconstructs a chain of related events. These are related but not identical: one product can have multiple legitimate transactions.

## Matching Strategy
1. Normalize identifiers and preserve original values.
2. Try a strong identifier, such as product namespace + serial number, and validate uniqueness and event direction.
3. If absent, generate candidates using weaker attributes such as partner + product.
4. Filter by temporal ordering, quantity availability, contract scope and other domain constraints.
5. Resolve only sufficiently supported matches; retain ambiguity for review.

```text
Incoming resale -> exact candidate? -> validate -> link
                -> otherwise block by partner/product
                -> filter candidates -> unique plausible match or review
```

## Example
A reseller reports product P on June 10 without a serial number. Candidate purchases: June 1 (10 units), June 8 (5), June 12 (20). The last is excluded if purchase must precede resale. Two eligible candidates remain; choosing the newest is a heuristic, not proof. If a six-unit resale is reported, matching may require allocation across purchases, depending on the business rules.

## Design Decisions
- A composite key can identify an entity only if uniqueness is verified in its scope.
- Blocking limits comparisons but may miss true matches when keys are erroneous.
- Distinguish hard constraints from soft ranking signals; a unique candidate is not necessarily correct.
- Store source record IDs, matching method, evidence, rule version and decision status.
- Make retries idempotent and prevent over-allocation of available quantities.
- Evaluate precision and recall on reviewed examples; calibrate scores before interpreting them as probabilities.

## Related Concepts
- [[Channel Sales and Distribution]]
- [[Contract and Rebate Management]]
- [[Channel Inventory Management]]

# References
- Generalized learning from a user-provided professional presentation (December 2026 ingestion; original internal material intentionally not stored). Examples and broader design guidance are educational synthesis, not company-specific policy.
