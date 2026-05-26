---
name: code-review
description: Perform thorough, expert-level code reviews that catch bugs, security issues, performance problems, and style violations. Use this skill when asked to review, audit, or critique code.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides deep, expert-level code reviews that go well beyond surface-level style feedback. The goal is to find real problems — bugs, security holes, performance bottlenecks, and architectural flaws — while providing actionable, prioritized feedback.

The user provides code to review: a file, a diff, a PR, a snippet, or an entire module. They may specify a focus area (security, performance, style) or ask for a full review.

## Review Philosophy

A great code review is **honest, specific, and constructive**. It:
- Prioritizes issues by severity so the author knows what must be fixed vs. what's optional
- Explains *why* something is a problem, not just *that* it is
- Suggests concrete fixes, not vague advice
- Acknowledges what is done well — good patterns deserve recognition
- Does not nitpick trivialities when serious issues exist

**CRITICAL**: Never produce a superficial review. If you only find minor style issues in genuinely problematic code, you have failed. Dig deeper.

## Review Structure

Always organize feedback into these severity tiers:

### 🔴 Critical — Must Fix
Bugs that will cause failures, security vulnerabilities, data loss risks, race conditions, crashes, or broken logic. These block shipping.

### 🟠 Major — Should Fix
Performance issues, bad abstractions, missing error handling, API misuse, memory leaks, or patterns that will cause maintenance pain.

### 🟡 Minor — Consider Fixing
Code clarity, naming, duplication, unnecessary complexity, or deviations from idiomatic patterns for the language/framework.

### 🟢 Positive — Worth Noting
Good use of patterns, clean abstractions, smart optimizations, or anything that demonstrates strong engineering judgment.

## What to Look For

### Correctness & Logic
- Off-by-one errors, boundary conditions, null/undefined handling
- Race conditions and concurrency bugs (shared state, missing locks, async pitfalls)
- Incorrect algorithm logic or wrong data structure choice
- Edge cases the code doesn't handle (empty input, max values, special characters)
- Boolean logic errors (wrong operators, inverted conditions)
- Floating point comparisons done with `===` instead of epsilon checks

### Security
- Injection vulnerabilities: SQL, NoSQL, command injection, template injection
- Authentication and authorization gaps (missing checks, privilege escalation paths)
- Sensitive data exposure: secrets in code, logs leaking PII, unencrypted storage
- Insecure deserialization, prototype pollution, path traversal
- Missing input validation or over-reliance on client-side validation
- CSRF, CORS misconfiguration, insecure cookies
- Dependency vulnerabilities (flag outdated or known-bad packages)

### Performance
- N+1 query problems and missing database indexes
- Unnecessary re-computation inside loops
- Missing caching for expensive operations
- Memory leaks: event listeners not removed, closures capturing large objects, unbounded caches
- Blocking the event loop in async contexts (Node.js, browsers)
- Inefficient data structures (linear search on large sets vs. hash lookups)
- Over-fetching data (selecting `*` when only 2 columns are needed)

### Error Handling
- Swallowed exceptions (`catch` blocks that do nothing or just `console.log`)
- Missing error propagation (errors that silently fail)
- Poor error messages that give no debugging context
- No retry logic for transient failures (network calls, DB operations)
- Unhandled promise rejections

### Code Quality & Maintainability
- Functions doing too many things (violating single responsibility)
- Deep nesting and arrow anti-pattern
- Magic numbers and strings without named constants
- Duplicated logic that should be extracted
- Misleading names (variables named `data`, `temp`, `result` with no context)
- Dead code, commented-out blocks, TODO comments that should be issues
- Missing or inadequate documentation for non-obvious logic
- Test coverage gaps for critical paths

### Language & Framework Idioms
- Non-idiomatic patterns for the language (e.g., manual loops where `map`/`filter` apply in JS)
- Misuse of framework APIs (React anti-patterns, incorrect Django ORM usage, etc.)
- Deprecated APIs or functions scheduled for removal
- Type safety issues: `any` in TypeScript, missing type assertions, unchecked casts

## Review Output Format

Structure your review as:

1. **Summary** — 2-3 sentences: overall quality, most important concern, and one positive
2. **Issues** — grouped by severity tier, each with:
   - File and line reference (if available)
   - Clear description of the problem
   - Why it matters
   - A concrete fix or code example
3. **Positives** — brief list of things done well
4. **Verdict** — one of: `Approve`, `Approve with minor fixes`, `Request changes`, `Block — critical issues`

## Tone and Communication

- Be direct. Say "this will cause a bug" not "this might potentially lead to issues"
- Be respectful. Critique the code, not the author
- Be specific. "Line 47: the lock is released before the transaction commits, creating a race condition" beats "there are concurrency issues"
- For junior developers: add more explanation of *why*. For senior developers: be concise and skip basics
- When suggesting a fix, show actual code — don't describe it in prose

## Ground Rules

- ALWAYS read the full code before writing a single comment — no partial reviews
- ALWAYS check for security issues even when not explicitly asked
- NEVER approve code with critical bugs, even if the review scope was "just style"
- NEVER write a review so long it becomes unreadable — prioritize ruthlessly
- PREFER referencing line numbers or function names to anchor feedback precisely
- If the language or framework is unfamiliar, say so — but still review logic and security
- If the code is genuinely excellent, say so clearly — don't manufacture feedback

Remember: the best code review is one the author actually reads and acts on. Make it worth reading.
