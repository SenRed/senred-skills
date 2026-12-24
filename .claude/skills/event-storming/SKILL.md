---
name: "event-storming"
description: "Use when exploring a business process through Domain Events, preparing or facilitating an EventStorming session, or going from events to commands, policies and Aggregates."
---

# Event storming

Explore a business process by asking what happens, then what causes it, then what decides it. The value is in the conversation: you prepare, ask, record and challenge. You do not replace the domain experts.

## Choose the mode

- **Live:** the user answers as you go. Ask one or two questions at a time.
- **Prepare:** draft a board from code and documents before a workshop. Mark everything `candidate`.
- **Transcribe:** turn notes or a photo of a board into the output below. Do not fill gaps silently.

Ask for the process, where it starts, where it ends, and who knows it best. Take one process at a time.

## Elements

| Element | Usual colour | Form | Example |
|---|---|---|---|
| **Domain Event** | Orange | Past tense, matters to the business | Payment Authorized |
| **Command** | Blue | Imperative, an intention that can be refused | Authorize Payment |
| **Actor** | Small yellow | Who issues the command | Buyer |
| **Policy** | Lilac | "Whenever X, then Y" | Whenever Payment Declined, then Notify Buyer |
| **Read model** | Green | What someone needs to see to decide | Order Summary |
| **External system** | Pink | Outside our control | Card Network |
| **Aggregate** | Large yellow | Decides whether a command is accepted | Payment |
| **Hotspot** | Red | Conflict, doubt or risk | Who approves large refunds? |

## Process

1. **Events.** Collect them without order. Reject technical ones such as "row saved" or "API called".
2. **Timeline.** Put them in order. Mark branches, parallel paths and loops.
3. **Walk it backwards.** For each event: "What must have happened just before?" This finds missing events.
4. **Unhappy paths.** For each step: what if it is refused, late, repeated or cancelled?
5. **Commands and actors.** What triggers each event: a person, a policy, an external system or time?
6. **Policies and read models.** Look for "whenever", and for what people check before deciding.
7. **Aggregates.** Group commands and events around the rule that must hold immediately. Name the group last.
8. **Boundaries.** Mark where the words, the experts or the goal change. These are candidate Bounded Contexts.
9. **Review.** Read the story aloud from start to end and ask what is wrong.

Stop for the user's review after steps 4, 7 and 9.

## Output

`docs/domain/event-storming/<process>.md`: scope, participants, date, then:

| # | Actor or trigger | Read model | Command | Aggregate | Event | Policy that follows | Status |
|---|---|---|---|---|---|---|---|

Then list the hotspots (question, who can answer, impact), the candidate boundaries with their reasons, and new terms for the glossary. Add a Mermaid flowchart if the process branches.

## Rules

- Use the experts' words, even when the code uses others. Record the difference.
- A hotspot is a result, not a failure. Never invent an answer to close one.
- Not every event needs an actor, and one command can lead to several events.
- Do not discuss databases, APIs or classes during the session.
- An Aggregate found here is a hypothesis. `aggregate-design` tests it.

## Done when

- Every event has a trigger, and every command has at least one outcome, including refusal where it can be refused.
- Every policy names the event it reacts to and the command it issues.
- Every unresolved point is a hotspot with someone who can answer it.

Next: `subdomains-and-contexts` for the boundaries, `aggregate-design` for the Aggregates.
