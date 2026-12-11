2026-12-11

Tags: [[3 - Tags/business domain|business domain]]

# Channel Inventory Management

## Core Idea
Inventory is a stock measured at a point in time; receipts, shipments, returns and adjustments are flows measured over an interval.

$$
I_{end}=I_{begin}+Inflows-Outflows+Adjustments
$$
Use mutually exclusive movement categories and consistent signs. Adjustments can be positive or negative.

## Tier-Specific Accounting
A distributor may receive goods from a manufacturer and other distributors, return goods, transfer stock downstream and sell directly to consumers. A reseller may primarily receive goods from distributors and sell to consumers. Each node has its own balance equation. Internal transfers cancel only when consolidating both sides of a network and accounting for goods in transit consistently.

## Example
Opening stock 100; receipts 40; supplier returns 5; downstream transfers 60; direct sales 10; stock adjustment -2. Expected closing inventory = 63. A physical snapshot of 61 implies a reconciliation difference of -2, not proof of theft or any particular cause.

## Snapshots vs Movements
A snapshot gives a reported balance at a timestamp. A movement ledger explains changes. Reconcile the calculated balance to a comparable snapshot by product, partner, location, unit and cutoff. Late events, duplicates, missing movements, transit and inconsistent units can cause discrepancies.

## Design Trade-offs
- Preserve event and ingestion timestamps; allow controlled restatement of late data.
- Avoid counting a return twice through both negative sales and a separate receipt.
- Negative calculated balances signal investigation, not necessarily physically negative stock.
- Excess or shortage requires demand, lead time and target stock context; a positive balance alone does not imply healthy inventory.

## Related Concepts
- [[Channel Sales and Distribution]]
- [[Entity Resolution and Transaction Traceability]]

# References
- Generalized learning from a user-provided professional presentation (December 2026 ingestion; original internal material intentionally not stored). Examples and broader design guidance are educational synthesis, not company-specific policy.
