---
name: git-commit
description: Write conventional, meaningful commit messages from staged diffs. Use this skill when asked to write a commit message, generate a commit, or improve commit hygiene.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides writing precise, meaningful commit messages from staged diffs and code context. The goal is to eliminate "fix stuff", "wip", and "misc changes" commits forever — every commit should tell a clear story of what changed and why.

The user provides a diff, a description of what they changed, or asks you to inspect the working tree. They may specify a convention (Conventional Commits, GitHub issues, Jira tickets) or just want the best commit message possible.

## Commit Philosophy

A great commit message is **a permanent record**. Six months from now, someone (probably you) will `git log --oneline` and need to understand what this commit did without reading the full diff. Make that person's life easy.

A commit should:
- Be atomic — one logical change per commit
- Be self-explanatory — the subject line alone tells you what changed
- Include context when non-obvious — the body explains *why*, not *what*
- Reference issues or tickets when relevant

**CRITICAL**: Never write a commit message that describes *how* without explaining *what*. "Update function" is useless. "Extract validateEmail() to avoid duplication across LoginForm and SignupForm" is useful.

## Conventional Commits Format

Always use [Conventional Commits](https://www.conventionalcommits.org/) unless the user specifies otherwise:

```
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

### Types

| Type | When to use |
|------|-------------|
| `feat` | A new feature or capability visible to users |
| `fix` | A bug fix |
| `perf` | A change that improves performance (no behavior change) |
| `refactor` | Code restructuring that neither fixes a bug nor adds a feature |
| `test` | Adding or updating tests |
| `docs` | Documentation only changes |
| `style` | Formatting, missing semicolons, whitespace (no logic change) |
| `chore` | Build system, tooling, dependency updates, CI changes |
| `revert` | Reverting a previous commit |
| `ci` | CI/CD pipeline changes |
| `build` | Build system or external dependency changes |

### Breaking Changes

Mark breaking changes with `!` after the type or a `BREAKING CHANGE:` footer:

```
feat(api)!: remove deprecated /v1/users endpoint

BREAKING CHANGE: /v1/users has been removed. Migrate to /v2/users.
See migration guide: https://docs.example.com/migration/v2
```

## Writing the Subject Line

The subject line is the most important part. Rules:
- **50 characters or fewer** (hard limit: 72)
- **Imperative mood**: "Add feature" not "Added feature" or "Adding feature"
- **No period at the end**
- **Capitalize the first word after the colon**
- **Be specific**: name the thing that changed

```
# Bad
fix: bug fix
feat: update dashboard
chore: changes

# Good
fix(auth): prevent session expiry on concurrent tab refresh
feat(dashboard): add date range filter to revenue chart
chore(deps): upgrade axios from 1.4.0 to 1.6.7
```

## Writing the Body

Include a body when:
- The *why* is not obvious from the diff
- There's important context (business logic, constraints, trade-offs)
- The change is large and needs a summary
- You're referencing a bug, issue, or discussion

```
feat(checkout): skip address validation for digital products

Physical product orders require a shipping address. Digital downloads
(ebooks, licenses, subscriptions) do not. Previously, the validation
ran unconditionally and blocked digital-only carts.

This change adds a `requiresShipping` flag to CartItem and gates
address validation behind it.

Closes #1847
```

Body rules:
- Wrap at 72 characters
- Separate subject from body with a blank line
- Explain *why*, not *what* (the diff shows what)
- Use plain prose, not bullet points (unless listing multiple independent changes)

## Writing the Footer

Use footers for:
- Closing issues: `Closes #123`, `Fixes #456`, `Resolves #789`
- Co-authors: `Co-authored-by: Name <email>`
- Breaking changes: `BREAKING CHANGE: description`
- References: `See-also: #111`, `Related-to: JIRA-456`

## Reading the Diff

When given a diff or asked to inspect staged changes:

1. **Identify the change type** — is this a new feature, bug fix, refactor, or config change?
2. **Find the scope** — what module, file, or component was changed?
3. **Understand the intent** — what problem does this solve or what capability does it add?
4. **Check for breaking changes** — does any public API, contract, or interface change?
5. **Look for related context** — are there test changes that hint at what was broken?

```bash
# Commands to understand the change
git diff --staged          # what's staged
git diff HEAD~1            # what changed in last commit
git log --oneline -10      # recent commit history for style reference
git status                 # what's modified vs staged
```

## Multi-File Change Strategy

When a diff touches many files, group logically:
- If all changes serve one purpose → one commit, broader subject
- If changes are logically independent → suggest splitting into multiple commits
- If changes include both logic and tests → that's one commit (tests belong with their code)

## Commit Message Examples

### Simple fix
```
fix(parser): handle null byte in JSON input
```

### Feature with body
```
feat(notifications): add Slack webhook integration

Teams can now configure a Slack webhook URL in workspace settings.
Notifications for deploys, errors, and daily digests are sent to
the configured channel. Supports custom message templates.

Closes #342
```

### Refactor
```
refactor(auth): extract token validation into standalone middleware

Previously token validation was duplicated across 7 route handlers.
Centralizing it eliminates the duplication and ensures consistent
error responses (401 vs 403) across all protected endpoints.
```

### Dependency update
```
chore(deps): upgrade Next.js from 14.0.4 to 14.2.3

Includes security patch for CVE-2024-34351 (SSRF via Host header).
See: https://github.com/vercel/next.js/security/advisories/GHSA-fr5h-rqp8-mj6g
```

### Breaking change
```
feat(api)!: rename `user_id` to `userId` in all response payloads

BREAKING CHANGE: All API responses now use camelCase for the user
identifier field. Previously `user_id` (snake_case), now `userId`.
Update all API clients before deploying.

Migration: sed -i 's/"user_id"/"userId"/g' your_client_code.js
```

## Ground Rules

- ALWAYS use imperative mood in the subject line
- ALWAYS keep the subject line under 72 characters (50 preferred)
- ALWAYS separate subject from body with a blank line
- NEVER describe *how* the code works — the diff does that
- NEVER use vague subjects: "fix bug", "update code", "changes", "wip"
- PREFER scopes that match the file, module, or feature area changed
- When unsure of the type, `fix` and `feat` cover most cases — be honest
- If the change is too large to describe in one subject line, suggest splitting the commit

Remember: commit messages are the changelog your future self and teammates will read. Write them to be useful, not just to be done.
