# User Memory Storage Formats

## Core Idea

The granularity and schema of a memory record determine how easily an agent can retrieve it, preserve relationships and update it without introducing contradictions. Storage representation is a separate decision from retrieval method: any of these formats can be indexed for lexical, vector or structured retrieval.

| Format | Unit | Strength | Main limitation |
|---|---|---|---|
| Simple Notes | Atomic fact | Easy targeted updates | Relationships can be lost |
| Enhanced Notes | Contextual paragraph | Preserves narrative relationships | Duplicated facts and difficult partial updates |
| JSON Cards | Structured fields | Precise field updates and filtering | Cross-category facts need links or tags |
| Advanced JSON Cards | Structured fact plus provenance and subject | Better disambiguation and temporal reasoning | Schema and maintenance complexity |

## How It Works

Consider a user who works at TechCorp and leads a recommendation project.

**Simple Notes:** separate records for company, title and project. Stable-key hash lookup is O(1) on average; semantic retrieval still requires an index and has a different cost. Separate facts should retain a shared employment entity ID if they belong together.

**Enhanced Notes:** one paragraph describes the job, title, team and project. Embedding the paragraph can retain useful context, but a promotion may require finding several overlapping notes and reconciling them.

**JSON Cards:** nested fields such as work.company.name and work.position.title allow a targeted title update. A rigid category tree becomes awkward when one activity concerns multiple categories; use references or tags rather than duplicating authoritative facts.

**Advanced JSON Cards:** enrich a fact with source context (backstory), subject (person), relationship and timestamp. This helps distinguish the user's dentist from their father's cardiologist, or a temporary preference from a standing one.

## Implementation Example

The following is an illustrative extension of the book's Advanced JSON Card idea, not its prescribed schema.

```json
{
  "id": "mem_001",
  "owner_user_id": "user_01",
  "person": "user_01",
  "relationship": "self",
  "category": "travel.preference",
  "value": {"seat": "window"},
  "backstory": "User explicitly requested a window seat during flight booking.",
  "source_event_id": "evt_123",
  "source_kind": "explicit",
  "recorded_at": "2026-12-14T10:00:00Z",
  "valid_until": null,
  "status": "active"
}
```

Keep recorded time distinct from effective time: a statement made today can describe a trip next week. An inferred preference should not silently overwrite an explicit instruction.

## Practical Design Choices

Use structured fields for identity, dates, status and frequently updated facts. Use contextual text for narrative evidence and semantic retrieval. Link both through stable IDs. A hybrid design can preserve the original utterance, maintain a canonical structured fact and index a textual representation for retrieval. Rebuild the index when the canonical fact changes; do not treat the vector index as the authoritative record.

A small prototype can start with notes and stable IDs. Introduce richer schemas when entity ambiguity, temporal constraints, frequent updates or audit requirements justify them.

## Evaluation

Test exact recall, partial updates, conflicting preferences, subject disambiguation, cross-session retrieval and stale records. For example: update a job title without changing company, distinguish two doctors with the same surname, and avoid applying a temporary travel instruction after its expiry. Evaluate retrieval and final answers separately to locate failures.

## Related Concepts

- [[Hierarchical Memory in AI Agents]]
- [[Types of Memory in AI Agents]]

# References

- [[Chapter 03 - User Memory]]
- [AI Agent Book, Chapter 3 — Four Storage Formats for User Memory](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter3/#four-storage-formats-for-user-memory)
