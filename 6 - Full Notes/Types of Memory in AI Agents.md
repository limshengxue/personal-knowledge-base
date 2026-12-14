# Types of Memory in AI Agents

## Core Idea

Cognitive science distinguishes episodic, semantic and procedural memory. In agent engineering these are useful analogies for three kinds of retained knowledge: experiences, facts and reusable ways of doing things. They describe the meaning of a record, not necessarily its database format or physical storage location.

| Type | Question answered | Agent example | Typical maintenance |
|---|---|---|---|
| Episodic | What happened? | A Tokyo trip was booked on a certain date | Record outcome, time and participants |
| Semantic | What is true or preferred? | User prefers window seats | Merge, correct, qualify or expire facts |
| Procedural | How should a task be performed? | Search flights, confirm preferences, apply loyalty details | Version, test and revise procedures |

## Episodic Memory

Stores specific experiences with their temporal and situational context. Include participants, relevant entities, actions and outcomes. A planned trip is not the same as a completed trip; preserve status and update it when evidence arrives. Episodic memory may be extracted from a trajectory, but the trajectory is a more detailed execution log.

## Semantic Memory

Stores facts and concepts, including user preferences and confirmed relationships. Facts can be explicitly stated or inferred across episodes. Preserve the source and distinguish the two. A user requesting electronic bank documents while abroad does not necessarily dislike paper mail permanently. Store the condition and expiry rather than overgeneralizing.

## Procedural Memory

Stores reusable skills, routines and task strategies. An agent analogue might be a workflow, skill file, validated checklist or executable policy. For example: search direct flights, check seat availability, confirm with the user, apply loyalty details and request a special meal where supported.

Procedures should have clear preconditions, permission boundaries, expected outcomes and a version. A successful past action does not automatically authorize its repetition. Validate learned procedures before using them for consequential actions.

## How the Types Work Together

A user books an ANA flight with a window seat and vegetarian meal. The episode records this particular booking and its outcome. Semantic memory stores the explicit seat and dietary preferences. Procedural memory provides a reusable flight-booking routine. In a future booking, the agent retrieves relevant preferences and applies the routine, while the new workflow state tracks whether this specific booking has actually succeeded.

Repeated episodes may support a semantic inference, but frequency alone does not establish a permanent preference. A procedural improvement may be learned from successful or failed episodes, but it should be tested rather than automatically promoted to a global rule.

## Practical Use

- Episodic retrieval: filter by time, participant, entity and outcome; use semantic search for narrative similarity.
- Semantic retrieval: use stable keys and entity links for exact facts, plus semantic search for relevance.
- Procedural retrieval: select a versioned skill or policy by task intent and preconditions, then enforce permissions at execution.

One storage system can represent all three types; a memory record's type is independent of whether it is a simple note or an advanced JSON card.

## Failure Modes

Confusing an episode with a durable fact creates overgeneralization; confusing a preference with an authorization risks unwanted actions; confusing a recorded procedure with business state can cause an agent to repeat completed work. Preserve provenance, scope and timestamps, and evaluate each type independently.

## Related Concepts

- [[Hierarchical Memory in AI Agents]]
- [[User Memory Storage Formats]]

# References

- [[Chapter 03 - User Memory]]
- [AI Agent Book, Chapter 3 — Cognitive Science Foundations of User Memory](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter3/#cognitive-science-foundations-of-user-memory)
