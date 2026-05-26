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
| `code-review` | Perform thorough, expert-level code reviews. Catches bugs, security issues, and performance problems with prioritized feedback. | Development |
| `git-commit` | Write conventional, meaningful commit messages from staged diffs. No more "fix stuff" commits. | Development |
| `api-design` | Design clean, consistent REST or GraphQL APIs. Covers resource modeling, versioning, error handling, and documentation. | Development |
| `test-writer` | Generate unit, integration, and e2e tests with good coverage, edge cases, and readable test names. | Development |
| `db-schema` | Design normalized database schemas, write migrations, and advise on indexing and query patterns. | Development |
| `security-audit` | Expert security audits of code and architecture. Identifies OWASP vulnerabilities, secrets leakage, and authentication flaws. | Security |
| `refactor` | Refactor code for clarity, maintainability, and SOLID principles — without changing behavior. | Development |
| `performance` | Profile and optimize slow code — algorithmic complexity, caching, lazy loading, bundle size. | Development |
| `docs-writer` | Write README files, JSDoc/TSDoc, inline comments, and technical documentation in clear prose. | Productivity |
| `debug` | Systematic debugging — reads error traces, narrows root cause, suggests precise fixes. | Development |

## Install All Skills at Once

Use the `walnut-ai` superpower to install all official skills in one command:

```
/superpower install walnut-ai
```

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
│   ├── frontend-design/
│   │   └── SKILL.md
│   ├── code-review/
│   │   └── SKILL.md
│   ├── git-commit/
│   │   └── SKILL.md
│   ├── api-design/
│   │   └── SKILL.md
│   ├── test-writer/
│   │   └── SKILL.md
│   ├── db-schema/
│   │   └── SKILL.md
│   ├── security-audit/
│   │   └── SKILL.md
│   ├── refactor/
│   │   └── SKILL.md
│   ├── performance/
│   │   └── SKILL.md
│   ├── docs-writer/
│   │   └── SKILL.md
│   └── debug/
│       └── SKILL.md
├── superpowers/
│   └── walnut-ai/
│       └── SUPERPOWER.json
└── README.md
```

## License

MIT
