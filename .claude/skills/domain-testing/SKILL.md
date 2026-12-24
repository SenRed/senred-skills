---
name: "domain-testing"
description: "Use when writing or reviewing tests for a domain model: scenario tests in the domain's language, invariant tests, and turning feature files into automated tests."
---

# Domain testing

A domain test should read like a rule that an expert could confirm. If it only makes sense to someone who knows the code, rewrite it.

## Before writing tests

1. Read the glossary and any `.feature` files (default `docs/scenarios/`).
2. Find the project's test framework, naming and helpers. Use them. Do not add a BDD tool unless the user asks: plain tests can express scenarios.
3. List the rules to cover and show the list to the user, including rules you are unsure about.

## Shape

```text
test "a capture cannot exceed the authorized amount"
  given  a payment authorized for 100 EUR, of which 80 EUR is captured
  when   30 EUR is captured
  then   it is refused because the capture exceeds the authorization
  and    the captured amount is still 80 EUR
```

- **Name** the rule, not the method: not `testCapture2`.
- **Given** uses builders with domain names: `aPayment().authorizedFor(eur(100))`. Show only what matters to this rule.
- **When** is one business action.
- **Then** checks the outcome, events or refusal through public behavior, never private fields.

## What to cover

| Target | Tests |
|---|---|
| Aggregate | Each command accepted; each invariant attacked; each forbidden transition; events recorded; nothing changed after a refusal |
| Value Object | Creation refused when invalid, equality, operations, rounding and limits |
| Policy or Process Manager | Reaction to the event, duplicate event, late event, timeout |
| Application Service | Load, call, save; not found; concurrent change |
| Repository and adapters | Integration test against the real technology; translation of unknown and error values |
| Published contract | Old consumers can still read the new version |

Test the exact limit, just below it and just above it. Property-based tests suit rules such as "captured never exceeds authorized".

## Test doubles

- Domain tests need none: real objects, no database, no framework. Pass time in as a value.
- In application tests, prefer in-memory implementations of ports.
- Do not mock Aggregates or Value Objects.
- Avoid checking that a method was called. Check what changed.

## From scenarios to tests

- Keep the scenario's `@id` in the test name or tag, so each can be found from the other.
- Automate at the lowest level that proves the behavior: domain first, end to end only for a few critical journeys.
- If a scenario and the code disagree, do not pick a winner. Show both and ask.

## Rules

- When fixing a bug, first write the test that fails because of it.
- See each new test fail once for the right reason before trusting it.
- Never weaken or delete a test to make the build pass. Ask.
- If a test is hard to write, question the design. The Aggregate may be too big, or a rule in the wrong place.
- Coverage shows what is not tested. It does not prove that rules are.

## Done when

- Every invariant has a test that tries to break it.
- Every refusal has a test.
- Test names, read as a list, describe the business rules.
- Domain tests run in seconds without infrastructure.
