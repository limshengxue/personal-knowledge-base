# Chapter 03 - User Memory

## Cognitive Science Foundations of User Memory

Episodic memory stores specific events along with their time, participants, and course. A human example is “dinner with colleagues at the Italian restaurant last Wednesday”; in an Agent, it might correspond to “the user plans to fly ANA to Tokyo next Friday,” together with whether the booking later succeeded or was changed.

Semantic memory stores facts and concepts. A human example is “the capital of Italy is Rome”; in an Agent, it might correspond to “the user is vegetarian” or “the user prefers window seats.” Such information can come from the user’s explicit statements or be generalized from many experiences; recording the source helps distinguish the two.

Procedural memory concerns skills and behavioral routines. A human example is riding a bicycle; in Agent engineering, a reusable procedure is the analogue, for example “search for direct flights → confirm the seat preference → use the frequent flyer number → order a meal.

## User Memory and Knowledge Base

Suppose a user told an assistant last week that they prefer window seats, and today says only “Book me another ticket to Tokyo.” Where does this request recover that earlier preference from? And if the airline changed its baggage rules yesterday, where should the assistant look up the new terms? The previous chapter discussed how to organize the context of a single task. This chapter asks where to recover what a user has said, where to find an airline’s new rules, and when each of these two kinds of material should be updated.

**User memory** organizes information around a particular user, recording their preferences, habits, needs, and experiences so that the Agent can keep serving them according to their circumstances in later sessions. A **knowledge base** is shared by many users within a defined scope of permissions; examples include industry regulations, corporate operating procedures, and technical documentation. The former helps the Agent understand whom it is serving; the latter supplies the domain knowledge needed to complete tasks.

Both must solve the same problems: how to store information and how to find it when it is needed. Both also run into conflicting facts, stale content, and missed retrievals. Vector retrieval, structured indexing, and knowledge compression apply to both kinds of system. Figure 3-1 shows how this chapter is organized: we first discuss how user memory is represented and managed, then introduce retrieval-augmented generation (RAG), and finally apply retrieval methods to cross-session memory and to more complex forms of knowledge organization.

Figure 3-1: Chapter Knowledge Map · [Source figure](https://bojieli.github.io/ai-agent-book/astro/book-en/images/revised/fig3-1.svg)

## User Memory System

Take the sentence “I’m abroad next week, so please email me any bank documents” and break it down. The user has stated a trip with a time limit and, within that trip, specified how they want to receive documents. When the bank proposes mailing paperwork, the assistant can use this to ask for electronic delivery; once the trip is over and the question of mail comes up again, it has to look at the conditions as they stand then. If the system stores only “the user dislikes paper mail,” it may well retrieve that memory later and still apply it to the wrong situation.

Now consider flights. If the user says “That 1,250 ticket last time was more expensive than I expected,” the system can save at least the quote, the budget at the time, the travel context, and this piece of feedback. The next time a similar situation arises, the model can treat over-budget quotes more carefully. If the user separately says “From now on, always check with me first for family trips,” that sets an explicit condition for asking before any future family trip. This lets us distinguish three kinds of information: what the user actually said, the conditions under which they said it, and what the model inferred from the experience.

At the end of a session, an LLM can be asked to organize these records and write the facts with lasting value into persistent storage. When a new task begins, only the records that are relevant and still applicable are brought into the context.

For example, a user provides the following information while booking a flight:

```
User: Help me book a flight to Tokyo next Friday. I prefer window seats
      and I'm vegetarian, so I'll need a special meal.
Agent: I'll search for flights to Tokyo for next Friday...
       [calls flight_search tool, returns 3 options]
Agent: Here are your options. Based on your preference, I've filtered for
       window seat availability. Shall I book the ANA direct flight?
User: Yes, and use my United MileagePlus number 12345678.
```

After the session ends, a memory extractor can distill four records:

```
Extracted memories:
- User prefers window seats (preference)
- User is vegetarian, needs special meals on flights (dietary restriction)
- User's United MileagePlus number: 12345678 (loyalty program)
- User has travel plans to Tokyo (recent activity)
```

The example involves three kinds of processing. **Selective extraction** keeps the seat preference, the dietary requirement, and the membership number, and filters out transient details such as “the search returned three options.” **Abstraction** turns the window-seat preference the user stated explicitly into a rule that future bookings can use. **Structuring** labels each fact with a category so that it is easy to retrieve and update. The Tokyo trip should also record its departure date and current status: “next Friday” has to be resolved against the session date, and the status should be updated once the trip is over or canceled. In this way, long-term preferences and recent activities can each be maintained according to how long they remain valid.

The product description of the personal assistant Today gives an example. A user says they train every Tuesday and Thursday and are preparing for a half marathon. Six weeks later, sleep data the user has authorized the assistant to access shows that they slept very little the night before. The assistant puts these two pieces of information together and suggests moving that day’s high-intensity interval session. How long should each fact be remembered? The training plan stays useful for the whole build-up to the race, while last night’s sleep record should carry its date. Even if the user accepts this one change, next Thursday’s session stays on the original schedule unless the user says the change should be permanent. Today also separates making a suggestion from changing the calendar into two steps, and the second step requires the user’s confirmation.[1](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter3/#user-content-fn-ch3-today)

### Evaluating Memory Capabilities: A Three-Level Framework

The public benchmark **LoCoMo** (Long-term Conversational Memory) contains long dialogues averaging about 300 turns across as many as 35 sessions, and tests memory through question answering, event summarization, and multimodal dialogue generation. The questions fall into five categories. Single-hop questions can be answered from one session; multi-hop questions require piecing together clues from several sessions; temporal-reasoning questions additionally require working out the order in which events happened. Open-domain knowledge questions require combining what the user said with outside knowledge. To continue the booking example: if the user has said only “I’m going to Tokyo next week,” answering “What currency is used at the destination?” requires both remembering the Tokyo clue and knowing that Japan uses the yen. If the question asks for a flight number the user never mentioned, the assistant should point out that the information is missing. Recognizing such unanswerable questions is exactly what the adversarial category tests.[2](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter3/#user-content-fn-ch3-locomo)

Drawing on benchmarks of this kind and on the practice of memory products, I group the capabilities that deserve attention into eight categories:

- **Personal Information Retention**: Accurately storing and retrieving long-term information such as the user’s identity.
- **Preference Tracking**: Recording the user’s preferences and updating them when the user states new ones explicitly.
- **Context Switching**: Picking up the relevant background again after the topic changes.
- **Memory Update**: Handling additions to and corrections of existing facts.
- **Multi-Session Continuity**: Using previously saved information in a new session.
- **Complex Reasoning**: Connecting several memory fragments. For example, if the user once mentioned a peanut allergy, a conversation about Thai food should draw on that and remind them to check the ingredients.
- **Temporal Awareness**: Storing dates, resolving relative time expressions, and calculating the intervals between events.
- **Conflict Resolution**: Detecting inconsistent information and judging it by source, time, and the person or object it applies to.

Built around the actual tasks Agents perform, this book further adopts a three-level evaluation framework. Experiments 3-1 and 3-2 first use it to compare memory representations; Experiments 3-9 and 3-11 then use the same framework to evaluate retrieval methods.

**Level 1: Basic Recall.** Accurately storing and retrieving unambiguous information that the user provides directly. For example, if the user says “My membership number is 12345,” the full number should be available when they book a ticket later. This level mainly checks whether facts are lost, confused, or altered.

**Level 2: Multi-Session Retrieval.** Gathering all the relevant information from sessions held at different times and involving different people or things, then judging whom the current request concerns and which records it needs. If the user owns two cars but says only “Schedule maintenance for my car,” the system should first retrieve information about both cars and ask which one is meant. When the user asks about a loan’s status, the system must distinguish the contract actually in force from quotes the user asked about in the past. When the user cancels a “Los Angeles trip,” the flights, hotels, and other bookings must be linked to that same trip.

**Level 3: Proactive Service.** Identifying, from the current task, related matters the user has not spelled out one by one. For example, when booking an international flight, linking to passport information saved months earlier and checking whether its validity meets the trip’s requirements; when a phone breaks, gathering the device warranty, the credit card’s extended warranty, and the carrier’s insurance into a list of available options; when preparing tax documents, pulling together stock trades, freelance income, and property tax records from the whole year.

> **Experiment 3-1 ★: Evaluating Memory Systems with the Three-Level Framework**
>
> The evaluation set contains 20 cases per level, 60 in total. Level 1 consists mostly of single sessions; Levels 2 and 3 contain several sessions spanning different times and different people or things, to test entity linking, information updates, and proactive reminders.
>
> Each case runs in two steps. First the sessions are fed in one at a time: the model generates memories from the first session, and for every later session it receives only the existing memories and the new session, and produces updated memories. From that point on, the model can no longer read the earlier sessions; to answer a question about what was discussed, it can rely only on what was written into memory. After all the sessions have been processed, a new question is posed and the Agent must answer from memory.
>
> Scoring uses LLM-as-a-judge: an independent judge model checks the facts the answer covers, and any errors, against a reference answer and a scoring rubric. This run used Doubao Seed 1.6 to generate memories and answers and a Moonshot model to score them. The judge can see the original conversations; the answering model sees only the memories that survived to the end.
>
> How should the scorecard be read? Suppose the user just wants to recover the account number for their broadband service. In the Enhanced Notes group, the assistant gives the correct number. The judge awards 4 points each for accuracy, recall, and reasoning but only 1 point for proactiveness, and the case still passes. The program’s pass condition is at least 3 points (out of 4) on each of the first three criteria, with no important fact that the judge finds unsupported or contradicted by what was actually said. Proactiveness counts toward the overall score, so the pass count alone does not tell you how much the assistant volunteered help.

### The Hierarchical Structure of Memory

Answering “Which flight did I book last time?” requires finding a single event; answering “What seat do I prefer when booking?” requires retrieving a preference retained across many interactions. Both questions concern the same person, yet they call for records of different granularity and different ways of retrieving them.

A **trajectory** records, in chronological order, the events of a single Agent run: user messages, model responses, tool calls, and their results. When it is kept as an append-only event log, new events are added at the end and the original records are preserved for tracing. The Harness can select history from the trajectory, extract state from it, or generate summaries of it, in order to construct the context actually sent to the model on each turn.

**User long-term memory** stores information that is useful across sessions—preferences, relationships, summaries of past activities, and confirmed facts—and is assigned to its owner through an identifier such as a user ID. New statements may add to, correct, or replace old records, so long-term memory must be merged and updated. Reading and maintaining it can be done by the Agent explicitly calling tools, or triggered by the Harness when a session loads, when it ends, or during background consolidation.

**Business state** describes the logical stage a task has reached, such as “needs clarification,” “in progress,” “awaiting payment,” or “completed.” A program can inspect these states to decide which event to wait for next and which action to take. Chapter 6 discusses state management in event-driven architectures in more detail.

These three kinds of records work together: the trajectory provides the evidence of what was executed, long-term memory provides cross-session background, and business state tells where the current task stands. The rest of this section concentrates on how long-term memory is represented, managed, and retrieved.

### Four Storage Formats for User Memory

If all you need is to change an email address, it is best to be able to go straight to that one item; if you need to understand why the address was changed, you have to read the story behind it. The upper left of Figure 3-2 stores the email, company, and job title as separate entries, while the upper right writes the title, team, and project together. Now look at the two cards below: to update the job title later, or to tell who it was that went to the cardiologist, which field should you check in each?

Figure 3-2: Comparison of Four Memory Strategies · [Source figure](https://bojieli.github.io/ai-agent-book/astro/book-en/images/revised/fig3-2.svg)

**Simple Notes** write each memory as one short fact, such as “User email: [john@example.com](mailto:john@example.com).” A single record is easy to read and write; when a hash table locates it by a stable key, lookups and updates usually take O(1) time on average. Semantic search over a large number of notes, however, requires a retrieval index. Splitting too finely also loses relationships: if “Works as a senior engineer at TechCorp, responsible for recommendation system development” is broken into three unconnected records for company, title, and project, the system later has to work out again whether they belong to the same job.

**Enhanced Notes** store a fact together with its background as a complete paragraph, for example: “The user is a senior software engineer at TechCorp, has worked in machine learning for three years, and currently leads a five-person recommendation system project.” The relationships among company, title, experience, and team are preserved within one paragraph. The cost is that some facts may be repeated across several paragraphs; when the job title changes, every related paragraph must be found and updated so that old and new records do not coexist.

**JSON Cards** organize information as “category—subcategory—key-value pair,” for example `personal.contact.email` and `work.position.title`. Changing the title field leaves `work.company.name` and the other fields intact, which makes JSON Cards well suited to partial updates. Designing the categories, however, means dealing with information that cuts across them: “Develops personal projects in Python on weekends” touches on time, technical preference, and activity at once. One can store a single activity record with several tags, or link the relevant categories by reference, so that these associations survive.

**Advanced JSON Cards** add, beyond the fact itself, the source context `backstory`, the subject `person`, the relationship to the user `relationship`, and a timestamp. These fields help the system determine whom the information belongs to, when it was learned, and in what situations it applies. For example, “Dr. Zhang” might be the user’s dentist or the user’s father’s cardiologist; storing the name together with the patient, the family relationship, and the specialty reduces confusion.

## Remarks

Source excerpt supplied by the reader on 2026-12-14; preserved as provided, without synthesis.

Co-authored by ChatGPT

# References

- https://bojieli.github.io/ai-agent-book/astro/book-en/chapter3/#cognitive-science-foundations-of-user-memory

- https://bojieli.github.io/ai-agent-book/astro/book-en/chapter3/#user-memory-system
