# senred-skills

Agent skills for software design and development.

## Skills

| Skill | Use it to |
|---|---|
| [`discover-ubiquitous-language`](.claude/skills/discover-ubiquitous-language/SKILL.md) | Extract a product's domain language from its repository: scenarios, glossary and functional areas, each backed by evidence |

## Use them

**In this repository:** open Claude Code here, then type `/discover-ubiquitous-language`.

**In all your projects:** copy the skills to your personal folder, then use them from any repository.

```sh
mkdir -p ~/.claude/skills
cp -R .claude/skills/* ~/.claude/skills/
```

## Add a skill

1. Create `.claude/skills/<skill-name>/SKILL.md`.
2. Start it with a `name` that matches the folder, and a `description` that says when to use it.
3. Add a row to the table above.
