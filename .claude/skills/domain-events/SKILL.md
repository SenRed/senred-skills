---
name: "domain-events"
description: "Use when naming, designing, publishing or consuming Domain Events, choosing between Domain and integration events, adding an outbox, or deciding whether Event Sourcing is justified."
---

# Domain Events

A Domain Event records something that happened and that the business cares about. It is a fact: it can be compensated, never refused or changed.

## Name and shape

- Past tense, in the context's language: `PaymentCaptured`, `SubscriptionExpired`.
- State the business meaning, not the data change. `CustomerRelocated`, not `CustomerUpdated` or `AddressFieldChanged`.
- Immutable. Include an event id, when it happened, the Aggregate's identity, and what consumers need to understand the fact.
- Use values and identities. Never put the Aggregate itself in an event.
- If nobody would react to it or ask about it, it may not be needed.

A message that tells someone what to do is a command: `SendInvoice`. Do not disguise it as an event.

## Domain events and integration events

| | Domain Event | Integration event |
|---|---|---|
| Audience | Inside the Bounded Context | Other contexts |
| Shape | Free to follow the model | A versioned contract (Published Language) |
| Change | Refactor with the code | Backward compatible, or a new version |

Translate one into the other at the boundary. Do not publish internal events directly: every consumer would then depend on your model.

## Publish

1. The Aggregate records the event while handling the command. It does not publish it.
2. The Application Service saves the Aggregate and its events in the **same transaction**, usually through an outbox table.
3. A separate process sends the outbox to the broker, and retries.

Saving to the database and then calling the broker directly can lose events. Calling the broker first can announce something that never happened. If the project does either, raise it.

An in-process handler is enough inside one context. Decide explicitly whether it runs inside the transaction or after it.

## Consume

- Expect duplicates. Make handlers idempotent, by event id or by checking state.
- Expect disorder. Rely on order only per Aggregate, and only if the broker guarantees it.
- One handler does one job and changes one Aggregate.
- Decide on retries, a dead-letter queue, and who looks at it.
- Ignore unknown fields.

For a process over several steps with timeouts or compensation, use a Process Manager (saga) with its own state. Do not hide the flow in a chain of handlers.

## Event Sourcing: only when justified

Event Sourcing stores the events as the source of truth. It is a separate decision from using Domain Events.

Consider it when at least one is true:

- The history itself is a business need: audit, disputes, regulation, ledgers.
- The business asks "what did we know at that date?"
- New questions must be answered from past behavior.

And accept the cost: event versioning forever, projections to build and rebuild, eventually consistent reads, snapshots for long streams, and a plan for erasing personal data.

"We might need it" and "it scales" are not reasons. An audit table may be enough. Apply it to one context or Aggregate, never to a whole system by default. Present the choice to the user; do not introduce it on your own.

## Output

Catalogue in `docs/domain/events.md`:

| Event | Context | Raised by | When | Data | Consumers | Internal or integration | Version |
|---|---|---|---|---|---|---|---|

## Done when

- Every event name is a past-tense business fact in the glossary's words.
- State and events cannot be saved one without the other.
- Every handler is safe to run twice, with a test that does so.
- Integration events are versioned and separate from internal ones.
