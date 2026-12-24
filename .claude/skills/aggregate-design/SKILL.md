---
name: "aggregate-design"
description: "Use when designing, implementing, splitting or reviewing an Aggregate, choosing a transaction boundary, or dealing with invariants, large object graphs or concurrency conflicts."
---

# Aggregate design

An Aggregate is a consistency boundary: what must be true together, immediately, after each transaction. It is not a tree of related data.

## Before writing code

1. Name the Bounded Context and read its glossary. Use its terms exactly.
2. Check the subdomain type. In a Supporting or Generic Subdomain with few rules, plain CRUD may be the right answer; say so.
3. Find how this project already writes Aggregates, persistence and events. Follow that style, unless it breaks a rule below; then raise it.
4. List the commands and the invariants, and show them to the user before coding.

## Vaughn Vernon's four rules

### 1. Protect true invariants inside the boundary

A true invariant must hold at every moment, or the business is harmed. Ask: "If this were wrong for five seconds, or five minutes, what would happen?"

- "Real harm": it is an invariant. Keep it inside.
- "We would notice and correct it": use eventual consistency.

### 2. Keep Aggregates small

Start with the root and its Value Objects. Add an inner Entity only if an invariant needs it. Large Aggregates load slowly and make users who change unrelated things conflict.

Warning signs: a collection that grows without limit, frequent concurrency conflicts, or commands that use only a small part of the data.

### 3. Reference other Aggregates by identity only

Hold `CustomerId`, not `Customer`. If a decision needs data from elsewhere, the Application Service gets it first and passes it in as a value.

### 4. Use eventual consistency outside the boundary

One transaction changes one Aggregate. The rest follows through Domain Events. Ask whose job it is to make the data consistent: if it is the user running this use case, consider the same transaction; if it is another user or the system, make it eventual.

Break a rule only for a stated reason, such as a missing messaging mechanism or a batch created in one user action. Record the reason next to the code.

## Implementation

- Only the root is reachable from outside. It has a global identity.
- Methods express intentions: `authorize()`, `capture(amount)`. No public setters.
- A method checks the rules first, then changes state, then records its event. If it refuses, nothing has changed.
- Creation goes through a constructor or factory that cannot produce an invalid Aggregate.
- Refusals use domain terms: `PaymentAlreadyCaptured`, not `IllegalStateException`.
- No repository, HTTP client, clock or framework call inside. Pass the current time and any outside data in.
- Protect each Aggregate with a version for optimistic concurrency.
- Never expose a mutable inner collection.

```text
Payment (root)
  id: PaymentId, orderId: OrderId, authorized: Money, captured: Money, status, version

  capture(amount, now):
    refuse unless status is Authorized          -> PaymentNotAuthorized
    refuse if captured + amount > authorized    -> CaptureExceedsAuthorization
    captured = captured + amount
    record PaymentCaptured(id, amount, now)
```

## Output

For a new or changed Aggregate, show this before the code:

| Item | Content |
|---|---|
| Name and context | |
| Commands | |
| Invariants, each with the harm if broken | |
| Inside the boundary, and which invariant needs it | |
| References by identity | |
| Events | |
| Eventual rules: acceptable delay, and what happens on failure | |

## Done when

- Everything inside the boundary is there because of a named invariant.
- Every invariant has a test that tries to break it.
- No use case changes two Aggregates in one transaction without a recorded reason.
- The code contains no setter that skips a rule.
