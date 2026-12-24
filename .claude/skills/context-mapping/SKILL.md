---
name: "context-mapping"
description: "Use when describing or choosing how Bounded Contexts or external systems integrate: Anticorruption Layer, Open Host Service, Published Language, Conformist, Customer-Supplier and others."
---

# Context mapping

Show how Bounded Contexts relate, both between teams and in code. Map what exists first, then what should change.

## Inputs

Read `docs/domain/contexts.md` if it exists; otherwise suggest `subdomains-and-contexts` first. Then look for real integrations: API clients, message topics, shared databases, shared libraries, file transfers, webhooks.

## Process

1. **List every integration** found, with its evidence.
2. **Set the direction.** Upstream influences downstream: if A can change its model and B has to follow, A is upstream. This is about influence, not who calls whom.
3. **Name the relationship** as it is today.
4. **Stop for review.** Ask about team relations, because code does not show them.
5. **Propose changes**, only where the current relationship causes a real problem.

## Relationships

**Between teams**

| Pattern | Use when | Watch for |
|---|---|---|
| **Partnership** | Two teams succeed or fail together and plan together | Needs constant coordination |
| **Shared Kernel** | A small model is truly common and jointly owned | Grows silently; keep it tiny and tested by both |
| **Customer-Supplier** | Upstream takes downstream needs into its planning | Needs a real commitment, not good intentions |
| **Conformist** | Upstream will not adapt and its model is good enough | Its model shapes yours |
| **Separate Ways** | Integrating costs more than it brings | Some duplication, accepted on purpose |

**In code**

| Pattern | Side | Use when |
|---|---|---|
| **Anticorruption Layer** | Downstream | The upstream model would damage yours: legacy, vendors, Core Subdomains |
| **Open Host Service** | Upstream | Several consumers need the same access |
| **Published Language** | Usually upstream | Exchanges need a documented, versioned format; often paired with Open Host Service |

**Big Ball of Mud** marks a system with no clear model. Draw a line around it, and use an Anticorruption Layer when integrating with it.

## Choose the downstream approach

1. Is the integration needed at all? If not: Separate Ways.
2. Is the downstream context Core, or is the upstream model poor or unstable? Anticorruption Layer.
3. Does upstream fit your needs and stay stable? Conformist is cheaper, and fine.
4. Can you influence upstream? Agree a Customer-Supplier relationship. An Anticorruption Layer can still protect the code.

## Anticorruption Layer rules

- The domain defines an interface in its own language. The layer implements it.
- Upstream types, codes and errors stop at the layer. None appear in the domain model.
- Translation is explicit and tested, including unknown and missing values.
- It contains translation only. A business rule found there belongs in the domain.

## Published Language rules

- It is a contract, not a dump of internal classes or tables.
- Version it. Add fields freely; removing or renaming needs a new version.
- Consumers ignore fields they do not know.

## Output

`docs/domain/context-map.md`, with a Mermaid diagram (arrows from upstream to downstream) and this table:

| Upstream | Downstream | Team relationship | Upstream pattern | Downstream pattern | Mechanism | Evidence | Problem | Proposed change |
|---|---|---|---|---|---|---|---|---|

Keep today's state and the target state visibly separate.

## Rules

- A shared database between contexts is hidden coupling. Always record it as a problem to discuss.
- Do not add an Anticorruption Layer everywhere. It costs code; say what it protects.
- Prefer events when downstream can accept a delay. Use a synchronous call only when it needs the answer now.
- For each synchronous call, say what happens when the other side is down.

## Done when

- Every integration in the code appears on the map with a direction and a pattern.
- Every external system is on the map.
- Every proposed change names the problem it solves.
