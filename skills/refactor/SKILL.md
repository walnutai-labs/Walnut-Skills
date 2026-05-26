---
name: refactor
description: Refactor code for clarity, maintainability, and SOLID principles without changing behavior. Use this skill when asked to clean up, restructure, simplify, or improve existing code.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides refactoring existing code to be clearer, more maintainable, and better structured — without changing what it does. The goal is code that's easier to understand, extend, and safely modify.

The user provides code to refactor: a function, class, module, or file. They may describe a specific problem ("this is too long", "too many parameters", "hard to test") or ask for a general cleanup.

## Refactoring Philosophy

**Refactoring is behavior-preserving transformation.** If you change what the code does while refactoring, you've introduced a bug, not an improvement.

The test for a good refactor: the code is easier to read, extend, or test — and all existing tests still pass. If there are no tests, the first step is often to write characterization tests that document current behavior before changing anything.

**CRITICAL**: Refactor in small, verifiable steps. A 500-line function rewritten in one shot is a rewrite, not a refactor. Each step should leave the code in a working state.

## Read Before Refactoring

Before touching anything:
1. Understand what the code does — completely
2. Identify what tests exist for it
3. Note the entry points and public interfaces
4. Understand the call sites — who depends on this code and how?

Never refactor blindly. A change that "looks cleaner" but breaks a subtle invariant is worse than the original.

## Smells to Target

### Functions / Methods

**Too long** — if a function is longer than ~30 lines, it's doing too much:
```typescript
// Smell: 80-line function that validates, saves, and sends email
async function createUser(data: unknown) { /* ... */ }

// Better: each step extracted
async function createUser(data: unknown) {
  const validated = validateUserInput(data);
  const user = await saveUser(validated);
  await sendWelcomeEmail(user);
  return user;
}
```

**Too many parameters** — more than 3-4 parameters signals missing abstraction:
```typescript
// Smell
function sendEmail(to: string, from: string, subject: string, body: string, 
                   isHtml: boolean, replyTo: string, cc: string[]) { ... }

// Better: parameter object
interface EmailOptions {
  to: string;
  from: string;
  subject: string;
  body: string;
  isHtml?: boolean;
  replyTo?: string;
  cc?: string[];
}
function sendEmail(options: EmailOptions) { ... }
```

**Does too many things** — violates Single Responsibility:
```typescript
// Smell: one function handles HTTP, validation, business logic, and DB
async function handleCreateOrder(req, res) {
  // parse body
  // validate
  // check inventory
  // calculate price
  // create order in DB
  // send confirmation email
  // return response
}

// Better: separate concerns
async function handleCreateOrder(req: Request, res: Response) {
  const input = parseCreateOrderRequest(req.body);
  const order = await orderService.create(input);
  res.status(201).json(serializeOrder(order));
}
```

**Boolean flag parameters** — a boolean parameter often means two functions in disguise:
```typescript
// Smell
function getUsers(includeDeleted: boolean) { ... }

// Better: two explicit functions
function getActiveUsers() { ... }
function getAllUsersIncludingDeleted() { ... }
```

### Naming

```typescript
// Smell: meaningless names
const d = new Date();
const arr = users.filter(u => u.active);
const res = await fetch(url);
function process(data: any) { ... }

// Better: names that express intent
const registrationDate = new Date();
const activeUsers = users.filter(u => u.isActive);
const profileResponse = await fetch(profileUrl);
function normalizeUserInput(rawInput: UserFormData): ValidatedUser { ... }
```

**Rules for naming:**
- Functions: verb + noun — `getUserById`, `validateEmail`, `sendWelcomeEmail`
- Booleans: `is`, `has`, `can`, `should` prefix — `isActive`, `hasPermission`
- Collections: plural — `users`, `orderItems`
- Avoid: `data`, `info`, `result`, `temp`, `obj`, `val`, `x`, `d`

### Duplication (DRY)

Don't abstract prematurely. The rule of three: duplicate once, abstract on the third occurrence.

```typescript
// Smell: identical validation in 4 route handlers
if (!email || !email.includes('@')) {
  return res.status(400).json({ error: 'Invalid email' });
}

// Better: shared validator
function assertValidEmail(email: unknown): asserts email is string {
  if (typeof email !== 'string' || !isValidEmail(email)) {
    throw new ValidationError('Invalid email address');
  }
}
```

### Complexity

**Deep nesting** — use early returns to flatten:
```typescript
// Smell: 4 levels of nesting
function processOrder(order) {
  if (order) {
    if (order.items.length > 0) {
      if (order.user.isVerified) {
        if (order.payment.status === 'paid') {
          // actual logic here
        }
      }
    }
  }
}

// Better: guard clauses
function processOrder(order: Order) {
  if (!order) throw new Error('Order is required');
  if (order.items.length === 0) throw new Error('Order has no items');
  if (!order.user.isVerified) throw new UnverifiedUserError();
  if (order.payment.status !== 'paid') throw new UnpaidOrderError();

  // actual logic here — at the top level
}
```

**Magic numbers and strings:**
```typescript
// Smell
if (user.failedAttempts >= 5) lockAccount();
const timeout = 86400000;

// Better
const MAX_FAILED_LOGIN_ATTEMPTS = 5;
const ONE_DAY_MS = 24 * 60 * 60 * 1000;

if (user.failedAttempts >= MAX_FAILED_LOGIN_ATTEMPTS) lockAccount();
const timeout = ONE_DAY_MS;
```

### Dead Code

Remove it. Don't comment it out:
```typescript
// Smell: commented-out code, unused variables, unreachable branches
// function oldApiCall() { ... }
const unusedFlag = true; // TODO: use this later
if (false) { doSomething(); }
```

## Refactoring Patterns

### Extract Function
Move a cohesive block of code into a named function:
```typescript
// Before
if (user.email.includes('@') && user.email.length <= 254) {
  // do something
}

// After
if (isValidEmail(user.email)) {
  // do something
}

function isValidEmail(email: string): boolean {
  return email.includes('@') && email.length <= 254;
}
```

### Extract Variable
Name intermediate values instead of chaining:
```typescript
// Before
if (order.items.reduce((sum, i) => sum + i.price * i.qty, 0) > 100) { ... }

// After
const orderTotal = order.items.reduce((sum, i) => sum + i.price * i.qty, 0);
const qualifiesForDiscount = orderTotal > 100;
if (qualifiesForDiscount) { ... }
```

### Replace Conditional with Polymorphism
When switching on a type to change behavior:
```typescript
// Smell
function getDiscount(user: User): number {
  if (user.plan === 'free') return 0;
  if (user.plan === 'pro') return 0.10;
  if (user.plan === 'enterprise') return 0.20;
  return 0;
}

// Better: map or strategy
const DISCOUNT_BY_PLAN: Record<string, number> = {
  free: 0,
  pro: 0.10,
  enterprise: 0.20,
};

function getDiscount(user: User): number {
  return DISCOUNT_BY_PLAN[user.plan] ?? 0;
}
```

### Introduce Parameter Object
Group related parameters:
```typescript
// Before
function createEvent(title: string, startDate: Date, endDate: Date, 
                     location: string, maxAttendees: number) { ... }

// After
interface CreateEventInput {
  title: string;
  startDate: Date;
  endDate: Date;
  location: string;
  maxAttendees: number;
}
function createEvent(input: CreateEventInput) { ... }
```

## Output Format

When refactoring, present:
1. **What was wrong** — name the specific smell(s) you're addressing
2. **The refactored code** — clean, complete version
3. **What changed** — a brief summary of the transformations applied
4. **What didn't change** — confirm behavior is preserved

If suggesting a multi-step refactor, list the steps in order with the state of the code after each step.

## Ground Rules

- ALWAYS read the full code before suggesting changes — no partial refactors
- ALWAYS preserve behavior — if behavior changes, call it out explicitly
- NEVER rename public APIs without noting it's a breaking change
- NEVER abstract prematurely — wait for the third duplication
- NEVER over-engineer — a flat, explicit function is better than a clever abstraction
- PREFER small, focused transformations over sweeping rewrites
- PREFER code that reads like prose — if you need a comment to explain it, extract it into a named function instead
- When tests don't exist: write characterization tests first, then refactor
- When asked to "clean up" without specifics: start with naming, then structure, then duplication

Remember: the best refactoring is invisible — the code works exactly the same but becomes a joy to read and change.
