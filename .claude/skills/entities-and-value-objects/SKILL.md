---
name: "entities-and-value-objects"
description: "Use when modeling domain concepts as Entities or Value Objects, replacing primitives with domain types, or moving behavior into an anemic domain model."
---

# Entities and Value Objects

Default to a Value Object. Use an Entity only when the business follows one particular thing through its changes.

## Decide

| Question | Value Object | Entity |
|---|---|---|
| Are two with the same content interchangeable? | Yes | No |
| Does anyone ask "which one"? | No | Yes |
| Does it have a history or lifecycle? | No | Yes |
| When it changes, what happens? | Replace it | It stays the same thing |

The answer depends on the Bounded Context. An address is usually a value for a shop, but can be an Entity for a company that maintains delivery points.

## Value Objects

- Immutable. An operation returns a new value.
- Equal by content.
- Valid from creation: an invalid one cannot exist.
- A complete concept: `Money(amount, currency)`, not a lone number.
- Carries behavior: `money.add()`, `period.overlaps()`, `email.domain()`.

Replace a primitive when it has rules, a unit or a format, when it travels with another field, or when two of the same type can be swapped by mistake (`OrderId` and `CustomerId`). Leave it alone when none of these apply.

Take care with money: never binary floating point, always a currency, and an explicit rounding rule confirmed by the business.

## Entities

- Identity is assigned at creation, never changes and defines equality.
- Use a typed identity: `PaymentId`, not a bare string.
- Keep few attributes. Move groups of related ones into Value Objects.
- Change state through named business operations.
- Model a lifecycle explicitly, and refuse forbidden transitions.

## Fix an anemic model

Signs: classes with only getters and setters, services full of `if (x.getStatus() == ...)`, the same check in several places, objects that are invalid until someone calls `validate()`.

Work in small steps, with tests passing after each:

1. Add tests for the current behavior if there are none.
2. Pick one rule in a service. Find the object that owns the data it uses.
3. Move the rule there as a method named by its intent.
4. Make callers use it, then remove the setter it replaces.
5. Group primitives that travel together into a Value Object.
6. Repeat with the next rule.

Do not add behavior just to have some. A read model, a DTO or a simple CRUD record may be plain data.

If a rule truly belongs to no single object, use a Domain Service: stateless, named in the domain's language, and rare.

## Fit the project

Use the language's own tools: records, data classes, structs, branded or opaque types. Follow existing conventions. Do not let the persistence framework force public setters or empty constructors into the model; if it must have them, keep them private or map separately.

## Done when

- Every Entity has a reason to be tracked by identity.
- No Value Object can be changed or created invalid.
- Each rule lives in one place, on the object that owns its data.
- Names match the glossary.
