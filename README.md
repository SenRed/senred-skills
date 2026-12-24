# senred-skills

Agent skills for software design and development, based on Domain-Driven Design and inspired by the work of Vaughn Vernon. Not affiliated with or endorsed by him.

## Skills

| Area | Skill | Use it to |
|---|---|---|
| Discovery | [`discover-ubiquitous-language`](.claude/skills/discover-ubiquitous-language/SKILL.md) | Extract a product's domain language: scenarios, glossary and functional areas, each backed by evidence |
| Strategic | [`event-storming`](.claude/skills/event-storming/SKILL.md) | Explore a process from events to commands to Aggregates |
| Strategic | [`subdomains-and-contexts`](.claude/skills/subdomains-and-contexts/SKILL.md) | Classify Core, Supporting and Generic Subdomains, and find Bounded Context boundaries |
| Strategic | [`context-mapping`](.claude/skills/context-mapping/SKILL.md) | Describe and choose the relationships between contexts |
| Tactical | [`aggregate-design`](.claude/skills/aggregate-design/SKILL.md) | Design Aggregates with Vernon's four rules |
| Tactical | [`entities-and-value-objects`](.claude/skills/entities-and-value-objects/SKILL.md) | Prefer Value Objects and fix anemic models |
| Tactical | [`domain-events`](.claude/skills/domain-events/SKILL.md) | Name, publish and consume events; decide on Event Sourcing |
| Tactical | [`application-and-repositories`](.claude/skills/application-and-repositories/SKILL.md) | Keep Application Services thin and the domain free of technology |
| Quality | [`domain-testing`](.claude/skills/domain-testing/SKILL.md) | Write scenario tests in the domain's language |
| Quality | [`ddd-review`](.claude/skills/ddd-review/SKILL.md) | Catch CRUD drift, oversized Aggregates and leaks between contexts |

## Suggested order

1. **Understand:** `discover-ubiquitous-language`, then `event-storming`
2. **Draw the boundaries:** `subdomains-and-contexts`, then `context-mapping`
3. **Build:** `aggregate-design`, `entities-and-value-objects`, `domain-events`, `application-and-repositories`, with `domain-testing` throughout
4. **Check:** `ddd-review`

On an existing codebase, you can start with `ddd-review`. Each skill also works on its own.

Results go to `docs/scenarios/` (language) and `docs/domain/` (design) in the project you are working on.

## Use them

**In this repository:** open Claude Code here, then type `/` and the skill name.

**In all your projects:** copy the skills to your personal folder, then use them from any repository.

```sh
mkdir -p ~/.claude/skills
cp -R .claude/skills/* ~/.claude/skills/
```

## Add a skill

1. Create `.claude/skills/<skill-name>/SKILL.md`.
2. Start it with a `name` that matches the folder, and a `description` that says when to use it.
3. Add a row to the table above.
