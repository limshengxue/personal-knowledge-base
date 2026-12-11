2026-12-11

Tags: [[3 - Tags/business domain|business domain]]

# Channel Sales and Distribution

## Core Idea
A distribution channel separates the manufacturer from the final consumer through intermediaries. Physical goods, invoices and reported resale events are related but are not the same records.

## How It Works
```text
Manufacturer -- sell-in --> Distributor (T1)
Distributor -- sell-through --> Reseller (T2)
Reseller -- sell-out --> End customer
Distributor -- direct sell-out --> End customer
```
These labels are illustrative channel conventions; companies may define sell-through differently. T1/T2 describe commercial relationships, not necessarily physical shipment hops. Direct sales bypass one or more intermediaries.

## Data Model
A transaction typically includes seller, buyer, product identifier, quantity, invoice date and transaction identifier. A serial number identifies a physical unit within its product namespace when available; a product number identifies a product type. A shipment may precede invoicing, and downstream reports may arrive later. Treat event time and ingestion time separately.

## Example
A manufacturer sells 100 laptops to a distributor, which sells 70 to a reseller; the reseller sells 45 to consumers. Manufacturer sell-in is 100, downstream transfer is 70, final sell-out is 45. Adding the three quantities would count the same units repeatedly. Assuming no other movements, distributor inventory is 30 and reseller inventory is 25.

## Design Trade-offs
- Define transaction grain and direction before aggregation.
- Reconcile returns and cancellations rather than treating every positive report as new demand.
- Do not assume a serial number is globally unique or always present.
- Separate channel revenue from end-customer demand; the same goods can produce multiple legitimate invoices.

## Related Concepts
- [[Contract and Rebate Management]]
- [[Channel Inventory Management]]
- [[Entity Resolution and Transaction Traceability]]

# References
- Generalized learning from a user-provided professional presentation (December 2026 ingestion; original internal material intentionally not stored). Examples and broader design guidance are educational synthesis, not company-specific policy.
