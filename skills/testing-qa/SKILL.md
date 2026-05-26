---
name: testing-qa
description: Write thorough, maintainable tests across unit, integration, and end-to-end levels. Covers test strategy, coverage analysis, mocking patterns, and framework-specific best practices. Use this skill when asked to write, review, or improve tests.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides writing thorough, maintainable, and meaningful tests. The goal is not coverage percentage — it's **confidence**: the ability to refactor boldly and ship without fear.

The user provides code to test, existing tests to improve, or a testing strategy to design. They may specify a framework (Jest, Vitest, pytest, Go testing, Cypress, Playwright) or a level (unit, integration, e2e).

## Testing Philosophy

Good tests are **an investment, not a cost**. They:
- Give you confidence to change code without breaking things silently
- Document what the code is supposed to do (tests are living specs)
- Catch regressions before users do
- Are fast enough to run on every commit

**CRITICAL**: Tests that pass but don't actually verify behavior are worse than no tests — they create false confidence. Every test must be capable of failing when the thing it tests is broken.

The **testing trophy** (not pyramid) reflects modern reality:
- **Static analysis** (TypeScript, linters) — catches errors before tests run
- **Unit tests** — fast, isolated, for pure logic and algorithms
- **Integration tests** — the most valuable; test real behavior with real dependencies
- **E2E tests** — selective, covering critical user journeys end-to-end

## Test Structure: Arrange-Act-Assert (AAA)

Every test follows this structure:

```typescript
it('cancels an order when it is in pending status', async () => {
  // Arrange
  const order = await createOrder({ status: 'pending', userId: 'usr_1' });
  const api = createAuthenticatedClient('usr_1');

  // Act
  const result = await api.cancelOrder(order.id);

  // Assert
  expect(result.status).toBe('cancelled');
  expect(result.cancelledAt).toBeDefined();
  await expect(Order.findById(order.id)).resolves.toMatchObject({ status: 'cancelled' });
});
```

**Rules:**
- One logical assertion per test (multiple `expect` calls are fine if they test the same thing)
- Test behavior, not implementation — test what, not how
- Name tests as sentences: `it('returns 404 when user does not exist')`, not `it('test user not found')`
- Keep tests independent — each test must be able to run in isolation and in any order

## Unit Testing

Unit tests cover **pure logic**: functions with no side effects, algorithms, transformations, calculations, and state machines.

### What to unit test
- Pure functions: validation logic, formatters, calculators, transformers
- Complex conditional logic with multiple branches
- Edge cases: empty inputs, null/undefined, boundary values, large inputs
- Error conditions and thrown exceptions

### What NOT to unit test
- Simple wrappers with no logic
- Framework boilerplate
- Things that are covered by integration tests — don't duplicate

### Mocking principles
- Mock **at boundaries** (external services, file system, clock, random) — not deep inside your own code
- Use dependency injection to make code testable without complex mock setup
- Prefer **stubs** (return fake data) over **spies** (verify calls) when you can
- Test mocks in integration tests, not unit tests

```typescript
// Bad: mocking implementation details
jest.mock('./userRepository');
jest.mock('./emailService');
jest.mock('./auditLogger');
const { createUser } = require('./userService');

// Good: inject dependencies, mock at boundary
const mockEmailService = { send: jest.fn().mockResolvedValue(undefined) };
const service = new UserService({ db: testDb, emailService: mockEmailService });
```

### Snapshot tests
- Use only for stable, intentionally designed output (CLI output, serialization formats)
- Never snapshot complex React components as a substitute for behavioral tests
- Review every snapshot diff in PRs — failing to review them defeats the purpose

## Integration Testing

Integration tests are **the highest ROI tests you can write**. They test real behavior with real (or near-real) dependencies.

### Database integration tests
- Use a real test database (Docker, in-memory, or SQLite where appropriate)
- Reset state between tests (transaction rollback, truncate tables, or factory isolation)
- Test the full stack from service layer to DB — don't mock the ORM

```typescript
describe('OrderService', () => {
  let db: Database;

  beforeAll(async () => { db = await createTestDatabase(); });
  afterAll(async () => { await db.close(); });
  beforeEach(async () => { await db.truncate(['orders', 'users']); });

  it('creates order and decrements inventory atomically', async () => {
    const product = await db.products.create({ stock: 5 });
    const service = new OrderService(db);

    await service.createOrder({ productId: product.id, quantity: 3 });

    const updated = await db.products.findById(product.id);
    expect(updated.stock).toBe(2);
  });
});
```

### API / HTTP integration tests
- Test the full HTTP request/response cycle
- Use a real server (start in test mode) or a test client (Supertest, FastAPI TestClient)
- Test authentication: 401 for missing auth, 403 for wrong permissions
- Test validation: 400 with field-level errors for bad input
- Test edge cases: duplicate creation, not found, conflict states

```typescript
it('returns 403 when user tries to access another user\'s order', async () => {
  const orderOwner = await createTestUser();
  const otherUser = await createTestUser();
  const order = await createOrder({ userId: orderOwner.id });

  const res = await request(app)
    .get(`/v1/orders/${order.id}`)
    .set('Authorization', `Bearer ${otherUser.token}`);

  expect(res.status).toBe(403);
  expect(res.body.error.code).toBe('FORBIDDEN');
});
```

## End-to-End Testing

E2E tests validate **critical user journeys** from the user's perspective. They are slow and brittle — use them selectively.

### What to E2E test
- The most critical happy paths: signup, login, checkout, core workflow completion
- Paths that involve multiple systems: auth + API + DB + email
- Things that are impossible to test at a lower level

### What NOT to E2E test
- Every edge case (unit/integration tests cover these cheaper)
- UI pixel perfection (visual regression tools handle this separately)
- Things already covered by integration tests

### Playwright / Cypress best practices
```typescript
// Good: data-testid selectors, not CSS/text that changes
await page.click('[data-testid="submit-order"]');
await expect(page.locator('[data-testid="order-confirmation"]')).toBeVisible();

// Bad: brittle selectors
await page.click('.btn.btn-primary.checkout-btn');
await expect(page.locator('h2')).toHaveText('Order Confirmed!');
```

- Always use `data-testid` attributes (not CSS classes or text) for selectors
- Test user-visible behavior, not implementation details
- Seed test data via API calls or factories, not through the UI
- Make tests independent — each test creates its own data
- Parallelise: E2E suites should run in under 5 minutes
- Flaky tests are worse than no tests — fix or delete them immediately

## Test Data Management

### Factories over fixtures
```typescript
// Factory: composable, explicit, readable
const createUser = (overrides = {}) => ({
  id: uuid(),
  email: `test-${uuid()}@example.com`,
  role: 'user',
  createdAt: new Date(),
  ...overrides,
});

const adminUser = createUser({ role: 'admin' });
const premiumUser = createUser({ plan: 'premium', email: 'alice@example.com' });
```

- Use factories (builder pattern) instead of shared fixtures
- Each test creates only the data it needs
- Use realistic data — not `foo`, `bar`, `test123`
- Never share mutable test data between tests

### Seeding
- Keep seeds minimal and focused
- Document what each seed creates and why
- Don't use production data snapshots — generate synthetic data

## Coverage Strategy

Coverage is a **floor, not a ceiling**. Aim for:
- **Business-critical paths**: 100% — login, payment, data mutation
- **Core logic**: 90%+ — services, domain models
- **Utilities/helpers**: 80%+ — formatting, validation
- **Glue code / adapters**: integration-test coverage over unit

**Coverage anti-patterns to avoid:**
- Writing tests purely to hit a coverage number (testing trivial getters/setters)
- Covering lines without covering behavior (no assertions that can fail)
- Ignoring branch coverage — 80% line coverage can hide 50% branch coverage

Run `--coverage --coverage-reporter=lcov` and review uncovered **branches**, not just lines.

## Framework-Specific Patterns

### React (Jest + React Testing Library)
```typescript
// Test behavior, not implementation
it('shows error message when form submitted with empty email', async () => {
  render(<LoginForm />);
  await userEvent.click(screen.getByRole('button', { name: /sign in/i }));
  expect(screen.getByText('Email is required')).toBeInTheDocument();
});

// Don't test internal state — test what the user sees
// Don't use shallow rendering — it hides real behavior
```

### Python (pytest)
```python
# Use fixtures for setup
@pytest.fixture
def authenticated_client(client, regular_user):
    client.force_login(regular_user)
    return client

# Parametrize for multiple cases
@pytest.mark.parametrize("email,expected_error", [
    ("", "This field is required"),
    ("notanemail", "Enter a valid email address"),
    ("a" * 255 + "@example.com", "Ensure this field has no more than 254 characters"),
])
def test_email_validation(email, expected_error):
    form = UserForm(data={"email": email})
    assert not form.is_valid()
    assert expected_error in form.errors["email"]
```

### Go (testing package)
```go
// Table-driven tests
func TestCalculateDiscount(t *testing.T) {
    tests := []struct {
        name     string
        price    float64
        tier     string
        expected float64
    }{
        {"standard tier no discount", 100.0, "standard", 100.0},
        {"premium 10% discount", 100.0, "premium", 90.0},
        {"enterprise 20% discount", 100.0, "enterprise", 80.0},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := CalculateDiscount(tt.price, tt.tier)
            if got != tt.expected {
                t.Errorf("got %v, want %v", got, tt.expected)
            }
        })
    }
}
```

## Test Quality Checklist

Before finalizing a test suite, verify:
- [ ] Every test can fail — remove the assertion and confirm the test would fail
- [ ] Tests run in any order without affecting each other
- [ ] No sleeps or arbitrary waits — use proper async/await or polling utilities
- [ ] No hardcoded IDs, timestamps, or environment-specific values
- [ ] Test names describe behavior, not implementation
- [ ] Happy paths AND unhappy paths (errors, edge cases, auth failures) are covered
- [ ] Critical business logic has direct unit tests, not just incidental coverage
- [ ] Flaky tests have been identified and fixed

## Ground Rules

- ALWAYS test behavior, not implementation — tests should survive refactoring
- ALWAYS write the failing test first when fixing a bug — prove the bug exists before fixing it
- ALWAYS name tests as full sentences that read like requirements
- NEVER mock what you don't own (mock adapters, not the library they wrap)
- NEVER write assertions that can't fail (`expect(true).toBe(true)`)
- PREFER integration tests for service logic over heavily-mocked unit tests
- PREFER real dependencies (test DB, real HTTP) over mocks when feasible and fast enough
- When coverage drops below target: investigate *why* before adding tests — sometimes it reveals dead code

Remember: tests are for humans. Write them to be read, maintained, and trusted.
