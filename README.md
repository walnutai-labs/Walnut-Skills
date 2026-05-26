# Walnut Skills

Official skills for [Walnut AI](https://walnut.ai) — the intelligent AI coding assistant for VS Code.

Skills are specialized instruction sets that give Walnut AI deep domain expertise. When invoked, a skill's instructions are injected into the conversation so Walnut AI follows them precisely.

## Install a Skill

In the Walnut AI chat, use the `/skill install` command:

```
/skill install frontend-design
```

## Remove a Skill

```
/skill remove frontend-design
```

## List Installed Skills

```
/skill list
```

## Available Skills

| Skill | Description | Category |
|-------|-------------|----------|
| `frontend-design` | Create distinctive, production-grade frontend interfaces. Avoids generic AI aesthetics. | Development |

## Adding a New Skill (For Contributors)

1. Create a folder: `skills/<skill-name>/`
2. Add a `SKILL.md` with YAML frontmatter:

```markdown
---
name: your-skill-name
description: One line description of when to use this skill
license: MIT
metadata:
  author: Your Name
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

# Your Skill Instructions

...full markdown instructions here...
```

3. Add an entry to `catalog.json`:

```json
"your-skill-name": {
  "name": "your-skill-name",
  "description": "One line description",
  "author": { "name": "Your Name" },
  "category": "development",
  "version": "1.0.0",
  "source": {
    "type": "github",
    "url": "https://github.com/walnutai-labs/Walnut-Skills",
    "path": "skills/your-skill-name",
    "ref": "main"
  }
}
```

4. Open a Pull Request.

## Structure

```
Walnut-Skills/
├── catalog.json                    ← skill registry
├── .walnut-plugin/
│   └── plugin.json                 ← plugin metadata
├── skills/
│   └── frontend-design/
│       └── SKILL.md
└── README.md
```

## License

MIT
