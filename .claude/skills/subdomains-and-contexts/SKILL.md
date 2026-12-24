---
name: "subdomains-and-contexts"
description: "Use when splitting a domain into Core, Supporting and Generic Subdomains, deciding build or buy, or finding and checking Bounded Context boundaries."
---

# Subdomains and Bounded Contexts

Decide where the business is different, and where each model starts and stops.

- A **subdomain** is part of the business problem. It exists whether or not there is software.
- A **Bounded Context** is part of the solution: a boundary inside which every term has one meaning.

Aim for one subdomain per context. Legacy systems often break this; record it as it is.

## Inputs

Read these if they exist: the corpus from `discover-ubiquitous-language` (default `docs/scenarios/`: `GLOSSARY.md`, `areas.yaml`, `QUESTIONS.md`), event storming results in `docs/domain/event-storming/`, then code modules, databases and team ownership.

Without a glossary, suggest running `discover-ubiquitous-language` first. If the user prefers to go on, mark every result as `candidate`.

## Process

1. **List the capabilities** the business needs, in its own words. Not modules, screens or tables.
2. **Classify each subdomain** with the questions below. Stop for approval: only the business can say what makes it win.
3. **Find boundary signals** and propose contexts.
4. **Test each boundary.** Stop for approval.
5. **Record** the result and the open questions.

## Classify subdomains

| Type | Test | Consequence |
|---|---|---|
| **Core** | Being better at this wins customers, and it is complex or changes often | Best people, full tactical design, build in-house |
| **Supporting** | Needed and specific to the business, but wins no customers | Simple design, build cheaply or outsource |
| **Generic** | Every company solves it the same way | Buy or adopt; isolate it behind an adapter |

- Ask: "If we did this only as well as our competitors, would we lose customers?"
- Expect few Core Subdomains. If most are Core, the question has not been answered yet.
- Critical is not the same as Core. Login must work, but it is usually Generic.
- The type can change over time. Date the decision.

## Find Bounded Contexts

Signals of a boundary, strongest first:

1. The same word has different meanings or different rules.
2. Different experts own the decisions.
3. A step in the process hands work over to other people or another goal.
4. The rules change at different times, for different reasons.
5. Data has a different lifecycle or consistency need.

Weak signals: a team, a repository, a service or a database schema. They show today's structure, not necessarily the right one.

## Test each boundary

- Can every term inside be defined in one sentence, without "it depends who you ask"?
- Can one team own it?
- Can its main use cases finish without a synchronous call to another context?
- Does a typical business change stay inside it?

If two contexts always change together, consider merging them. If a context needs two definitions of one word, split it.

## Output

`docs/domain/subdomains.md`:

| Subdomain | Type | Why | Build, buy or outsource | Contexts | Status | Date |
|---|---|---|---|---|---|---|

`docs/domain/contexts.md`, one section per context: name, purpose in one sentence, subdomain, owner, key terms, what it decides, what it does **not** cover, evidence, status (`candidate` or `confirmed`).

## Rules

- A Bounded Context is not automatically a microservice. Start with modules unless there is a reason to deploy separately.
- Do not create one shared `Customer`, `Product` or `User` model for all contexts.
- Name contexts after the business capability, never after a technology or a team.
- Only a person can mark a type or boundary `confirmed`.

## Done when

- Every subdomain has a type, a reason and a date.
- Every context passes the four tests, or its failure is recorded.
- Every glossary term with several meanings is explained by a boundary or listed as a question.

Next: `context-mapping` for the relationships between contexts.
