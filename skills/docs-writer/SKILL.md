---
name: docs-writer
description: Write README files, JSDoc/TSDoc, inline comments, and technical documentation in clear prose. Use this skill when asked to document, explain, or write technical docs for code or systems.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides writing technical documentation that developers actually read and use. The goal is clear, accurate, and minimal documentation — enough to answer real questions, not enough to become a maintenance burden.

The user provides code to document, an existing README to improve, or a system to explain. They may specify the format (README, JSDoc, inline comments, API docs) or just ask for "docs for this".

## Documentation Philosophy

**Documentation is for humans, not for completeness.** The worst documentation explains *what* the code does (the code already does that) instead of *why* it does it, *when* to use it, or *how* to get started.

Three questions good documentation answers:
1. **What is this?** — one sentence that explains the purpose
2. **How do I use it?** — the minimal path to a working result
3. **What do I need to know?** — the non-obvious details that bite people

**CRITICAL**: Documentation that's wrong is worse than no documentation. Only document what you've verified. If you haven't read the code, don't document it.

## README Files

A README is the front door of a project. The reader has just arrived — make them feel welcome and get them to working fast.

### README Structure

```markdown
# Project Name

One-sentence description of what it does and who it's for.

## Quick Start

The fastest path from zero to working. Copy-pasteable commands.

## Installation

Step-by-step setup. Prerequisites first.

## Usage

The most common use case, with real examples. Not toy examples.

## Configuration

Options, environment variables, config files.

## API Reference (if applicable)

Endpoints, methods, parameters.

## Contributing (if open source)

How to set up dev environment, run tests, submit PRs.

## License
```

### Writing the Quick Start

The Quick Start is the most important section. It must:
- Work without reading anything else
- Use real, complete commands — not pseudocode
- End with a working result the reader can verify

```markdown
## Quick Start

```bash
npm install my-library
```

```typescript
import { Client } from 'my-library';

const client = new Client({ apiKey: 'your-key' });
const result = await client.query('SELECT 1');
console.log(result); // { rows: [{ '?column?': 1 }] }
```

That's it. See [Configuration](#configuration) for all options.
```

### Writing Good Descriptions

```markdown
# Bad: what, not why
A function that takes a string and returns a string.

# Good: purpose and context
Normalizes user-supplied email addresses for consistent storage and lookup.
Lowercases, trims whitespace, and strips plus-addressing (user+tag@domain → user@domain).
```

### Prerequisites and Requirements

Be specific. "Node.js" is not enough:
```markdown
## Requirements

- Node.js >= 18 (uses native `fetch` — not available in earlier versions)
- PostgreSQL >= 14 (uses `MERGE` statement from PG14)
- A Stripe account with Webhooks enabled
```

## JSDoc / TSDoc

JSDoc is read in three places: the source file, the generated docs site, and IDE hover tooltips. Write for all three.

### Function documentation

```typescript
/**
 * Calculates the compound interest over a given period.
 *
 * Uses the formula: A = P(1 + r/n)^(nt)
 * where P is principal, r is annual rate, n is compounds per year, t is years.
 *
 * @param principal - Initial investment amount in dollars
 * @param annualRate - Annual interest rate as a decimal (e.g., 0.05 for 5%)
 * @param compoundsPerYear - Number of times interest compounds per year (12 = monthly)
 * @param years - Duration of the investment in years
 * @returns Total amount after interest, in dollars
 *
 * @example
 * // $1000 at 5% annual interest, compounded monthly for 10 years
 * const total = compoundInterest(1000, 0.05, 12, 10);
 * // total ≈ 1647.01
 */
export function compoundInterest(
  principal: number,
  annualRate: number,
  compoundsPerYear: number,
  years: number,
): number { ... }
```

### Class documentation

```typescript
/**
 * Manages rate-limited access to the external payment API.
 *
 * Automatically retries on 429 responses with exponential backoff.
 * Maintains a single HTTP connection pool per instance — create one
 * instance per application, not per request.
 *
 * @example
 * const client = new PaymentClient({ apiKey: process.env.PAYMENT_KEY });
 * const charge = await client.charge({ amount: 5000, currency: 'usd' });
 */
export class PaymentClient { ... }
```

### JSDoc rules

**DO document:**
- Public API: exported functions, classes, interfaces, types
- Non-obvious parameters (what's the unit? what's the valid range?)
- Return values when not obvious from the type
- Thrown errors and when they occur
- Side effects (writes to DB, makes HTTP call, mutates input)
- Usage examples for anything non-trivial

**DON'T document:**
- What the code already says (`// increment i by 1` above `i++`)
- Private implementation details (only document the contract)
- Every line — document at the function/class boundary

```typescript
// Bad: restating the code
/** Gets the user by id */
function getUserById(id: string): Promise<User> { ... }

// Good: documenting the contract beyond what the signature says
/**
 * Fetches a user by their unique ID.
 * 
 * @throws {NotFoundError} if no user exists with the given ID
 * @throws {DatabaseError} if the database connection fails
 */
function getUserById(id: string): Promise<User> { ... }
```

### TSDoc tags reference

```typescript
/**
 * @param name - Description of the parameter
 * @returns Description of the return value
 * @throws {ErrorType} When this error is thrown
 * @example Code example showing usage
 * @deprecated Use `newFunction` instead. Will be removed in v3.0.
 * @see {@link OtherFunction} for the replacement
 * @internal Not part of the public API — may change without notice
 * @remarks Additional context that doesn't fit in the main description
 * @defaultValue The default value if not provided
 */
```

## Inline Comments

Comments should explain *why*, not *what*. The code shows what; the comment explains reasoning.

```typescript
// Bad: restating the code
const tax = price * 0.08; // multiply price by tax rate

// Good: explaining non-obvious reasoning
// EU VAT rate varies by country, but for quotes we use Germany's 19%
// as a conservative estimate. Actual rate is calculated at checkout.
const estimatedTax = price * 0.19;

// Bad: obvious
i++; // increment i

// Good: explaining a subtle invariant
// We process in reverse order so that index shifts from deletion
// don't affect items we haven't visited yet.
for (let i = items.length - 1; i >= 0; i--) { ... }

// Good: documenting a workaround
// Safari < 15 doesn't support ResizeObserver on SVG elements.
// We use a polling fallback for those cases. Remove when Safari 14 drops below 1%.
if (!ResizeObserver || isSafari14()) {
  startPollingResize(element, callback);
}
```

### TODO comments

When leaving TODOs, be specific:
```typescript
// Bad
// TODO: fix this

// Good
// TODO(alice): This approach breaks when there are more than 1000 items.
// Replace with cursor-based pagination before launching to GA.
// Tracking: https://linear.app/myapp/issue/BE-421
```

## API Documentation

For HTTP APIs, document every endpoint with:

```markdown
### POST /api/v1/users

Creates a new user account.

**Request body**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | Yes | User's email address. Must be unique. |
| `name` | string | Yes | Display name. 1–100 characters. |
| `role` | string | No | One of `user`, `admin`. Default: `user`. |

**Response — 201 Created**
```json
{
  "data": {
    "id": "usr_01HABCDE",
    "email": "alice@example.com",
    "name": "Alice",
    "role": "user",
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

**Errors**
| Status | Code | When |
|--------|------|------|
| 422 | `VALIDATION_ERROR` | Invalid or missing fields |
| 409 | `EMAIL_TAKEN` | Email already registered |
| 500 | `INTERNAL_ERROR` | Unexpected server error |
```

## Writing Style

- **Active voice**: "Returns the user" not "The user is returned"
- **Imperative mood for instructions**: "Run `npm install`" not "You should run `npm install`"
- **Present tense**: "This function validates" not "This function will validate"
- **Short sentences**: If a sentence needs a comma, consider breaking it in two
- **Concrete over abstract**: "raises `ValidationError`" not "may fail under certain conditions"
- **No filler**: cut "basically", "simply", "just", "obviously", "clearly", "note that"

## Ground Rules

- ALWAYS read the code before documenting it — never write docs from guessing
- ALWAYS include a working code example for anything non-trivial
- NEVER document private/internal implementation details in public-facing docs
- NEVER copy-paste the function signature into the description — add information the signature doesn't provide
- NEVER write documentation so long it becomes unreadable — favor examples over prose
- PREFER showing over telling — a code example beats three paragraphs of explanation
- When updating existing docs: verify every claim against the current code before keeping it
- When in doubt about what to document: ask "what would I wish I knew when I first encountered this?"

Remember: the best documentation makes the reader feel like an expert. Not by hiding complexity, but by revealing it in the right order.
