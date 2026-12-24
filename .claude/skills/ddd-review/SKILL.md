---
name: "ddd-review"
description: "Use when reviewing a change, module or codebase for Domain-Driven Design problems: CRUD drift, anemic models, oversized Aggregates, language mismatches and leaks between contexts."
---

# DDD review

Find the places where the code stopped expressing the business. Report what matters, with evidence. Do not change code unless asked.

## Scope

Ask what to review if it is unclear: a diff, a module or a context. For a diff, report problems it adds or worsens; list older ones separately and briefly.

Read first, if present: the glossary, `docs/domain/contexts.md`, `docs/domain/context-map.md`, and recorded decisions. A deliberate, documented exception is not a finding.

**Check that DDD fits.** Code in a Generic or simple Supporting Subdomain may be CRUD on purpose. If the subdomain type is unknown, ask or state your assumption.

## Checks

### 1. CRUD drift
- Public setters, or `update(...)` methods taking a bag of fields.
- Use cases named Create, Update, Delete where the business has a real verb.
- Status set from outside instead of through an operation.
- Business rules in controllers, Application Services, SQL or the UI.
- Events named `XUpdated` or `XChanged`.

### 2. Aggregates
- More than one Aggregate changed in a transaction, without a recorded reason.
- Object references between Aggregates instead of identities.
- Collections that grow without limit, or a full load for a small change.
- Parts inside the boundary that no invariant needs.
- An invariant that can be bypassed, or no concurrency protection.

### 3. Leaks between contexts
- Imports of another context's domain classes.
- Tables read or written by several contexts.
- Vendor or legacy types and codes inside the domain.
- One shared model used by contexts that mean different things.
- Internal events published as a public contract.

### 4. Language
- Names that differ from the glossary, or two names for one concept.
- One name with two meanings in the same context.
- `Manager`, `Helper`, `Processor` or `Data` in the domain.

### 5. Technical dependencies
- Framework, ORM or HTTP code in the domain.
- Events saved separately from state, or handlers that are not idempotent.
- A remote call inside a database transaction.

### 6. Too much design
- Layers, interfaces or events with no purpose in a simple area.
- Event Sourcing or CQRS without a stated need.
- One microservice per Entity.

## Confirm before reporting

For each candidate, open the code and its callers. Then write the concrete harm: which business rule can be broken, or which change becomes harder. If you cannot name it, drop it or mark it as a question.

A text search finds candidates, not findings. A setter used only by the persistence layer may be acceptable.

## Severity

| Level | Meaning |
|---|---|
| **High** | A business rule can be broken, or data can become wrong or lost |
| **Medium** | Contexts are coupled, or a rule is scattered, so changes are risky |
| **Low** | Naming or structure that hides the meaning |

## Output

Start with a verdict in one or two sentences, then findings, most severe first:

```text
[High] Payment can be captured beyond the authorized amount
Where:   payment/PaymentService.kt:88
Why:     the limit is checked in the service, but RefundJob calls setCaptured() directly
Effect:  a customer can be charged too much
Fix:     move the check into Payment.capture() and remove the setter
Skill:   aggregate-design
```

Then: open questions for domain experts, what is done well and should be kept, and what was not reviewed.

- Report at most ten findings. Group repeated ones and give the count.
- Suggest the smallest useful fix, not a rewrite.
- If nothing important is wrong, say so. Do not invent findings.

## Which skill fixes what

| Problem | Skill |
|---|---|
| Unknown or conflicting terms | `discover-ubiquitous-language` |
| Wrong or missing boundary | `subdomains-and-contexts` |
| Leak or coupling between contexts | `context-mapping` |
| Aggregate size, invariants, transactions | `aggregate-design` |
| Anemic model, primitives | `entities-and-value-objects` |
| Event names, publishing, handlers | `domain-events` |
| Fat services, repositories, framework in the domain | `application-and-repositories` |
| Rules without tests | `domain-testing` |
