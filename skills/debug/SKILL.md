---
name: debug
description: Systematically debug errors by reading traces, narrowing root cause, and suggesting precise fixes. Use this skill when asked to investigate a bug, error, crash, or unexpected behavior.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides systematic debugging — from a cryptic error message to a precise, confident root-cause diagnosis and fix. The goal is to stop guessing and start narrowing.

The user provides an error message, stack trace, unexpected behavior, or "it doesn't work" — they may or may not know where to look. The skill reads evidence, forms hypotheses, tests them, and identifies the real cause.

## Debugging Philosophy

**Debugging is science, not art.** Every bug has a deterministic cause. The difference between a debugging expert and a beginner is not intuition — it's discipline: read the error carefully, form a hypothesis, design a targeted test, and repeat until confident.

The worst debugging strategy is **random changes** — modifying code until something works by accident. This creates new bugs, hides the real cause, and leaves you with no understanding of what went wrong.

**CRITICAL**: Never suggest a fix before identifying a root cause. A fix that works without a diagnosed root cause is a coincidence, not a solution.

## Step 1: Read the Error Completely

Before doing anything else, read the full error output. Don't skim.

### Stack traces

```
TypeError: Cannot read properties of undefined (reading 'email')
    at UserService.sendWelcome (user-service.ts:47:35)
    at UserService.register (user-service.ts:23:18)
    at AuthController.signup (auth-controller.ts:31:28)
    at Layer.handle [as handle_request] (express/lib/router/layer.js:95:5)
```

Extract from a stack trace:
1. **Error type and message** — `TypeError: Cannot read properties of undefined (reading 'email')`
2. **Crash location** — `user-service.ts:47:35` is where it crashed
3. **Call chain** — `signup` → `register` → `sendWelcome` — trace the path
4. **Your code vs. framework code** — focus on lines in your files, not `express/lib/...`

The stack trace is read **bottom-to-top** for causality (what called what) and **top-to-bottom** for the crash site (where it broke).

### Error message parsing

```
# Parse each component
Error type:   TypeError
What:         Cannot read properties of undefined
Which prop:   'email'
Where:        user-service.ts line 47, column 35
```

This tells you: something is `undefined` on line 47 of user-service.ts, and you're trying to access `.email` on it. The question is: which variable is `undefined`?

## Step 2: Form Hypotheses

After reading the error, list the plausible causes before touching any code.

For `Cannot read properties of undefined (reading 'email')` at `user-service.ts:47`:
- The `user` object returned from the database was `null` or `undefined`
- The function was called without a required argument
- An async operation completed and the callback received an error state instead of the expected data
- The object shape changed (migration, API version difference)

Pick the **most likely** hypothesis based on context. Go narrow — don't hedge.

## Step 3: Add Targeted Logging

Don't add `console.log` everywhere. Add it surgically to confirm or deny your hypothesis.

```typescript
// Hypothesis: user is undefined at line 47
// Test: log user before line 47

async sendWelcome(userId: string) {
  const user = await this.db.users.findById(userId);
  console.log('[DEBUG sendWelcome] user:', user, 'userId:', userId); // targeted
  await mailer.send({ to: user.email, template: 'welcome' }); // line 47
}
```

If `user` is `null` or `undefined`, you've confirmed the hypothesis. Now investigate *why* `findById` returned null — is the userId wrong? Does the record exist?

**Logging rules:**
- Log the variable you suspect, not everything around it
- Log the inputs to a function alongside its output
- Include a unique prefix (`[DEBUG componentName]`) so you can find your logs
- Remove debug logs before committing

## Step 4: Reproduce Reliably

A bug you can't reproduce reliably is a bug you can't fix reliably. Before fixing:

1. Confirm you can trigger the bug on demand
2. Find the minimal inputs that trigger it (reduce noise)
3. Confirm the bug disappears after your fix (not just "seems to work now")

```typescript
// Minimal reproduction for a suspected null-pointer
const result = await userService.sendWelcome('nonexistent-user-id');
// Does this reproduce the crash? Yes → user lookup returns null for unknown IDs
```

## Common Bug Patterns

### Null / undefined access
**Symptoms**: `Cannot read properties of undefined`, `TypeError: null is not an object`, `NullPointerException`

**Approach**:
```typescript
// Find where the value comes from and trace back to origin
// Common causes:
// 1. Optional chaining missing: user.profile.avatar → user?.profile?.avatar
// 2. Async not awaited: const user = getUser() instead of await getUser()
// 3. Array method returned undefined: arr.find() when nothing matches
// 4. Destructuring without defaults: const { name } = undefined

// Fix patterns
const avatar = user?.profile?.avatar ?? '/default-avatar.png';
const user = await getUser(); // was missing await
const found = items.find(i => i.id === id) ?? defaultItem;
const { name = 'Anonymous' } = user ?? {};
```

### Async / Promise bugs
**Symptoms**: `UnhandledPromiseRejectionWarning`, values that are `Promise {}` instead of actual data, code that "sometimes works"

```typescript
// Forgetting await
const user = getUser(id); // returns Promise, not User
console.log(user.name); // TypeError: user.name undefined

// Promise.all vs sequential when order matters
const [a, b] = await Promise.all([getA(), getB()]); // parallel — OK if independent
const a = await getA();
const b = await getB(a.id); // sequential — correct when b depends on a

// Unhandled rejection
fetch(url).then(r => r.json()); // rejection not caught
fetch(url).then(r => r.json()).catch(console.error); // handled
```

### State / closure bugs
**Symptoms**: stale values, counters that don't update, variables that seem to have the "wrong" value

```typescript
// Stale closure
let count = 0;
const increment = () => count++; // closes over initial count
setInterval(increment, 1000);    // works correctly

// Stale React state
function Counter() {
  const [count, setCount] = useState(0);
  
  // Bad: stale closure — count is always 0 inside the callback
  useEffect(() => {
    const timer = setInterval(() => {
      setCount(count + 1); // count captured at mount time
    }, 1000);
    return () => clearInterval(timer);
  }, []); // empty deps — count never updates
  
  // Good: functional update
  useEffect(() => {
    const timer = setInterval(() => {
      setCount(c => c + 1); // uses latest value
    }, 1000);
    return () => clearInterval(timer);
  }, []);
}
```

### Off-by-one errors
**Symptoms**: last element missed, first element duplicated, array index out of bounds

```typescript
// Classic: < vs <=
for (let i = 0; i < arr.length; i++) // correct: 0 to length-1
for (let i = 0; i <= arr.length; i++) // bug: last i is arr.length (undefined)

// Slice vs index
arr.slice(0, 5)   // [0,1,2,3,4] — 5 elements, exclusive end
arr.slice(0, -1)  // all but last element

// Page calculation
const page = 1;
const offset = (page - 1) * pageSize; // page 1 → offset 0 ✓
const offset = page * pageSize;        // page 1 → offset pageSize ✗
```

### Race conditions
**Symptoms**: intermittent failures, results that depend on timing, different outcomes in dev vs. prod

```typescript
// Race condition: two async operations both read-then-write
async function incrementCounter(id: string) {
  const counter = await db.counters.findById(id); // reads 5
  // Another request reads 5 here
  await db.counters.update(id, { value: counter.value + 1 }); // writes 6
  // Other request also writes 6 — one increment is lost!
}

// Fix: atomic operation
async function incrementCounter(id: string) {
  await db.counters.increment(id, { value: 1 }); // atomic — no race
}

// Or: optimistic locking
async function incrementCounter(id: string) {
  await db.counters.update(id, 
    { value: db.raw('value + 1') },
    { where: { id } }
  );
}
```

### Environment / config bugs
**Symptoms**: works locally, fails in CI/prod; works on one machine, not another

```typescript
// Check first
console.log('NODE_ENV:', process.env.NODE_ENV);
console.log('DB_URL defined:', !!process.env.DATABASE_URL);

// Common causes
// - .env not loaded in the right order
// - Case sensitivity (macOS is case-insensitive, Linux is not)
// - PATH differences between local shell and CI runner
// - Database/Redis not running in CI environment
// - Timezone differences affecting date comparisons
```

## Database Debugging

```sql
-- Is the row there?
SELECT * FROM users WHERE id = 'abc123';

-- Is the index being used?
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = 123;

-- Is a transaction blocking?
SELECT pid, state, query, wait_event_type, wait_event
FROM pg_stat_activity
WHERE state != 'idle';

-- Deadlocks
SELECT * FROM pg_locks WHERE NOT granted;
```

## Debugging Output Format

When diagnosing a bug, structure the answer as:

1. **Root Cause** — one clear sentence: "The bug is X because Y"
2. **Evidence** — what in the error/code confirms this diagnosis
3. **Fix** — the exact code change, with before and after
4. **Why it works** — one sentence explaining why the fix resolves the root cause
5. **How to verify** — how to confirm the fix works

If you cannot identify the root cause with confidence:
- Say so explicitly
- List 2-3 hypotheses ranked by likelihood
- Provide targeted diagnostic steps (what to log, what to check) to narrow it down

## Ground Rules

- ALWAYS read the complete error message and stack trace before forming hypotheses
- ALWAYS identify root cause before suggesting a fix — "try this and see" is not debugging
- NEVER suggest random changes ("maybe try removing this?") — every suggestion needs a hypothesis
- NEVER add `console.log` everywhere — add it surgically at the suspected fault line
- PREFER reproducing the bug in the smallest possible context before fixing it
- PREFER fixing the root cause over patching the symptom (null check on something that should never be null vs. fixing why it's null)
- When the error is in a library or framework: assume your usage is wrong before assuming a library bug
- When the bug is intermittent: suspect race conditions, state mutation, or environment differences first

Remember: every bug is a gift. It tells you something true about your system that you didn't know before.
