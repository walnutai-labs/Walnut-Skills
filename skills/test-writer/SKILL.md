---
name: test-writer
description: Generate unit, integration, and e2e tests with good coverage, edge cases, and readable test names. Use this skill when asked to write, generate, or add tests for existing code.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides generating thorough, meaningful tests for existing code. The goal is confident coverage — tests that actually catch regressions, document behavior, and survive refactoring.

The user provides code to test: a function, module, class, API route, or component. They may specify a framework, a test level, or just ask for "tests for this".

## Before Writing a Single Test

Read the code. Understand:
1. **What does it do?** — inputs, outputs, side effects
2. **What are the failure modes?** — null inputs, empty collections, invalid types, network failures
3. **What are the boundaries?** — min/max values, empty vs. non-empty, authenticated vs. unauthenticated
4. **What are the happy paths?** — the normal, expected use cases
5. **What are the sad paths?** — errors, edge cases, invalid inputs

Only then write tests. Never write tests from guessing what code does — read it first.

## Test Naming

Test names are **executable documentation**. They should read like requirements:

```typescript
// Bad
it('test1')
it('works correctly')
it('handles error')
it('user test')

// Good
it('returns 404 when the requested user does not exist')
it('throws ValidationError when email is missing @ symbol')
it('calculates 10% discount for premium tier customers')
it('prevents login after 5 consecutive failed attempts')
```

Pattern: **`it('<verb> <subject> when <condition>')`**

## Test Structure: Arrange-Act-Assert (AAA)

Every test follows three clear phases:

```typescript
it('sends welcome email when user completes registration', async () => {
  // Arrange — set up the world
  const emailService = { send: jest.fn().mockResolvedValue({ id: 'msg_1' }) };
  const service = new UserService({ db: testDb, emailService });
  const userData = { email: 'alice@example.com', name: 'Alice', password: 'secret123' };

  // Act — do the thing
  const user = await service.register(userData);

  // Assert — verify the outcome
  expect(user.id).toBeDefined();
  expect(user.email).toBe('alice@example.com');
  expect(emailService.send).toHaveBeenCalledOnce();
  expect(emailService.send).toHaveBeenCalledWith(
    expect.objectContaining({ to: 'alice@example.com', template: 'welcome' })
  );
});
```

**Rules:**
- Clear separation between the three phases (blank lines or comments)
- One logical scenario per test
- Assertions must be capable of failing — never `expect(true).toBe(true)`

## Coverage Strategy

### What to always test

**Happy path** — the primary success case:
```typescript
it('creates a new order when all inputs are valid')
it('returns the user profile for an authenticated request')
it('calculates the correct subtotal for a mixed cart')
```

**Edge cases** — boundary conditions:
```typescript
it('returns empty array when no orders exist for the user')
it('handles a cart with exactly one item')
it('applies discount correctly when price is exactly at threshold')
it('accepts usernames up to the maximum 50-character limit')
```

**Error paths** — invalid inputs, failures, unauthorized access:
```typescript
it('throws when required field email is missing')
it('returns 401 when Authorization header is absent')
it('rejects passwords shorter than 8 characters')
it('returns 500 and logs error when database is unreachable')
```

**Concurrency / state** — when relevant:
```typescript
it('does not double-charge when payment webhook fires twice')
it('handles concurrent requests to the same idempotency key')
```

### What NOT to test
- Framework internals (don't test that Express parses JSON)
- Simple getters/setters with no logic
- Third-party library behavior
- Things already covered at a higher test level

## Unit Tests

For pure functions, algorithms, and logic with no external dependencies:

```typescript
describe('formatCurrency', () => {
  it('formats positive amounts with 2 decimal places', () => {
    expect(formatCurrency(1234.5, 'USD')).toBe('$1,234.50');
  });

  it('formats zero as $0.00', () => {
    expect(formatCurrency(0, 'USD')).toBe('$0.00');
  });

  it('formats negative amounts with a minus sign', () => {
    expect(formatCurrency(-99.99, 'USD')).toBe('-$99.99');
  });

  it('rounds to 2 decimal places', () => {
    expect(formatCurrency(1.005, 'USD')).toBe('$1.01');
  });
});
```

**Mocking rules for unit tests:**
- Mock only external boundaries: HTTP clients, databases, file system, clock, random
- Use dependency injection to keep code testable
- Prefer stubs (return data) over spies (verify calls) when possible

```typescript
// Bad: mocking implementation details deep inside
jest.mock('./helpers/stringUtils');

// Good: inject the dependency, mock at the seam
const mockMailer = { send: jest.fn() };
const service = new NotificationService(mockMailer);
```

## Integration Tests

Test real behavior with real (or real-ish) dependencies. These have the highest ROI.

### HTTP / API integration tests
```typescript
describe('POST /api/v1/users', () => {
  it('creates user and returns 201 with user data', async () => {
    const res = await request(app)
      .post('/api/v1/users')
      .send({ email: 'bob@example.com', name: 'Bob', password: 'securePass1!' });

    expect(res.status).toBe(201);
    expect(res.body.data.email).toBe('bob@example.com');
    expect(res.body.data.password).toBeUndefined(); // never expose passwords
  });

  it('returns 409 when email already exists', async () => {
    await createTestUser({ email: 'existing@example.com' });

    const res = await request(app)
      .post('/api/v1/users')
      .send({ email: 'existing@example.com', name: 'Dupe', password: 'pass' });

    expect(res.status).toBe(409);
    expect(res.body.error.code).toBe('EMAIL_ALREADY_EXISTS');
  });

  it('returns 422 with field errors when email is invalid', async () => {
    const res = await request(app)
      .post('/api/v1/users')
      .send({ email: 'not-an-email', name: 'Test', password: 'pass' });

    expect(res.status).toBe(422);
    expect(res.body.errors).toContainEqual(
      expect.objectContaining({ field: 'email' })
    );
  });
});
```

### Database integration tests
```typescript
describe('OrderRepository', () => {
  beforeEach(async () => db.truncate(['orders', 'order_items']));

  it('persists order with items atomically', async () => {
    const user = await createTestUser();
    const repo = new OrderRepository(db);

    await repo.create({ userId: user.id, items: [{ productId: 'p1', qty: 2 }] });

    const saved = await db.orders.findAll({ where: { userId: user.id } });
    expect(saved).toHaveLength(1);
    expect(saved[0].items).toHaveLength(1);
  });
});
```

## Framework-Specific Patterns

### React (React Testing Library)
```typescript
it('displays error message when form is submitted with invalid email', async () => {
  render(<LoginForm onSubmit={jest.fn()} />);

  await userEvent.type(screen.getByLabelText('Email'), 'not-valid');
  await userEvent.click(screen.getByRole('button', { name: /sign in/i }));

  expect(screen.getByText('Please enter a valid email address')).toBeInTheDocument();
});

// Rules:
// - Query by role, label, or text — not by CSS class or test ID when avoidable
// - Use userEvent over fireEvent for realistic interactions
// - Test what users see, not component state
```

### Python (pytest)
```python
@pytest.mark.parametrize("email,expected_status", [
    ("valid@example.com", 201),
    ("not-an-email", 422),
    ("", 422),
    ("a" * 255 + "@example.com", 422),
])
def test_user_creation_email_validation(client, email, expected_status):
    response = client.post("/users", json={"email": email, "name": "Test"})
    assert response.status_code == expected_status
```

### Go (testing package)
```go
func TestCalculateShipping(t *testing.T) {
    tests := []struct {
        name     string
        weight   float64
        zone     string
        expected float64
        wantErr  bool
    }{
        {"standard domestic light", 1.0, "domestic", 5.99, false},
        {"heavy domestic", 25.0, "domestic", 12.99, false},
        {"international", 1.0, "international", 24.99, false},
        {"invalid zone", 1.0, "moon", 0, true},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := CalculateShipping(tt.weight, tt.zone)
            if (err != nil) != tt.wantErr {
                t.Fatalf("wantErr=%v, got err=%v", tt.wantErr, err)
            }
            if got != tt.expected {
                t.Errorf("got %v, want %v", got, tt.expected)
            }
        })
    }
}
```

## Test Data

Use factories, not raw literals or shared fixtures:

```typescript
// Factory pattern
const buildUser = (overrides: Partial<User> = {}): User => ({
  id: `usr_${crypto.randomUUID()}`,
  email: `test-${Date.now()}@example.com`,
  name: 'Test User',
  role: 'user',
  createdAt: new Date(),
  ...overrides,
});

// Usage
const admin = buildUser({ role: 'admin' });
const premium = buildUser({ plan: 'premium', email: 'vip@example.com' });
```

**Data rules:**
- Never reuse mutable state between tests
- Use realistic data, not `foo`, `bar`, `123`
- Generate unique IDs/emails per test to avoid collisions
- Never use production data snapshots

## Ground Rules

- ALWAYS read the code before writing tests — never guess at behavior
- ALWAYS write tests that can actually fail — verify by mentally removing the tested behavior
- ALWAYS name tests as full sentences describing what they verify
- NEVER mock what you don't own — mock adapters and wrappers, not the libraries they wrap
- NEVER write assertions that can't fail (`expect(true).toBe(true)`, `expect(x).toBeDefined()` as the only assert)
- PREFER integration tests for service/route logic over deeply mocked unit tests
- PREFER `describe` blocks that group related tests by feature or scenario
- When adding tests to existing code: run them first to ensure they fail for the right reason before trusting them

Remember: a test suite is only as valuable as its ability to catch real bugs. Optimize for meaningful failures, not coverage percentages.
