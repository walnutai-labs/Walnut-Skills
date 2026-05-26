---
name: api-design
description: Design clean, consistent, and developer-friendly REST or GraphQL APIs. Covers resource modeling, versioning, error handling, authentication, documentation, and best practices. Use this skill when asked to design, review, or improve an API.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides the design of clean, consistent, and developer-friendly APIs — REST or GraphQL — that are a pleasure to consume and easy to maintain and evolve over time.

The user provides a domain, feature set, existing API, or specification to design or improve. They may specify REST vs. GraphQL, target audience (internal, public, partner), or particular concerns (versioning, performance, security).

## API Design Philosophy

A great API is **a product, not just an endpoint**. It:
- Has a consistent mental model the consumer can predict
- Makes simple things trivially easy and complex things possible
- Fails gracefully with errors that tell you what went wrong and how to fix it
- Evolves without breaking existing consumers
- Is documented well enough that you rarely need to ask questions

**CRITICAL**: Never design an API purely from an implementation perspective. Always design from the **consumer's perspective** first. What does the caller need to do? What would feel natural?

## REST API Design

### Resource Modeling

Resources are nouns, not verbs. Model your domain as resources and use HTTP methods as the verbs.

**Good resource naming:**
```
GET    /users                    → list users
POST   /users                    → create user
GET    /users/{id}               → get user
PUT    /users/{id}               → replace user
PATCH  /users/{id}               → partial update user
DELETE /users/{id}               → delete user
GET    /users/{id}/orders        → list user's orders
POST   /users/{id}/orders        → create order for user
```

**Rules:**
- Use **plural nouns** for collections (`/users`, `/orders`, not `/user`, `/order`)
- Use **kebab-case** for multi-word resources (`/payment-methods`, not `/paymentMethods`)
- Nest resources to express ownership, but **max 2 levels deep** (`/users/{id}/orders`, not `/users/{id}/orders/{id}/items/{id}/details`)
- For actions that don't map to CRUD, use a **verb-noun sub-resource**: `POST /orders/{id}/cancel`, `POST /payments/{id}/refund`

### HTTP Methods & Status Codes

Use HTTP semantics correctly:

| Method | Semantics | Idempotent | Safe |
|--------|-----------|------------|------|
| GET | Read | Yes | Yes |
| POST | Create / action | No | No |
| PUT | Full replace | Yes | No |
| PATCH | Partial update | No | No |
| DELETE | Delete | Yes | No |

**Status codes — use them precisely:**
- `200 OK` — successful GET, PATCH, PUT
- `201 Created` — successful POST creating a resource (include `Location` header)
- `202 Accepted` — async operation accepted, not yet complete
- `204 No Content` — successful DELETE or action with no response body
- `400 Bad Request` — invalid request body or parameters (validation failure)
- `401 Unauthorized` — missing or invalid authentication
- `403 Forbidden` — authenticated but not authorized
- `404 Not Found` — resource doesn't exist
- `409 Conflict` — state conflict (duplicate, optimistic lock failure)
- `422 Unprocessable Entity` — syntactically valid but semantically invalid
- `429 Too Many Requests` — rate limited
- `500 Internal Server Error` — unexpected server failure (never expose internals)

### Request & Response Design

**Request bodies:**
- Use JSON (`Content-Type: application/json`)
- Accept both camelCase and snake_case where possible; document which you return
- Never require fields that have sensible defaults
- Validate all fields — return all validation errors at once, not one at a time

**Response bodies — consistent envelope:**
```json
// Success (single resource)
{
  "data": { "id": "usr_123", "email": "alice@example.com", "createdAt": "2024-01-15T10:30:00Z" }
}

// Success (collection)
{
  "data": [ ... ],
  "pagination": {
    "total": 150,
    "page": 1,
    "perPage": 20,
    "hasNext": true,
    "nextCursor": "eyJpZCI6MTAwfQ"
  }
}

// Error
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Request validation failed",
    "details": [
      { "field": "email", "message": "Must be a valid email address" },
      { "field": "age", "message": "Must be a positive integer" }
    ],
    "requestId": "req_abc123"
  }
}
```

**Field naming:**
- Use `camelCase` for JSON fields (JS/TypeScript consumers) or `snake_case` (Python/Ruby consumers) — pick one, document it, be consistent
- Use ISO 8601 for dates: `"2024-01-15T10:30:00Z"` (always UTC)
- Use strings for IDs that are not sequential integers (UUIDs, prefixed IDs like `usr_123`)

### Pagination

- Use **cursor-based pagination** for large datasets (stable ordering, no page drift)
- Use **offset pagination** only for small datasets with user-visible page numbers
- Always include `hasNext` (and `hasPrev` for offset), `total` when feasible
- Default page size should be reasonable (20–50); expose `limit` param with a max cap (100–1000)

### Filtering, Sorting, and Search

```
GET /orders?status=pending&createdAfter=2024-01-01&sort=-createdAt&limit=20
```

- Filtering: use query params matching field names (`status=active`)
- Date ranges: `createdAfter`, `createdBefore` (ISO 8601)
- Sorting: `sort=field` for ascending, `sort=-field` for descending; support comma-separated multi-sort
- Search: `q=search+term` for full-text; document what fields are searched
- Field selection (sparse fieldsets): `fields=id,email,createdAt` to reduce payload

### Versioning

- **URL versioning** is the most explicit and widely understood: `/v1/users`, `/v2/users`
- **Header versioning** (`API-Version: 2024-01-01`) is cleaner but harder for developers to discover
- Never remove or break a version without a deprecation window (minimum 6 months)
- Deprecation headers: `Deprecation: true`, `Sunset: Sat, 01 Jan 2025 00:00:00 GMT`
- Version the API, not individual endpoints

## GraphQL API Design

### Schema Design

```graphql
type User {
  id: ID!
  email: String!
  name: String!
  orders(first: Int, after: String, status: OrderStatus): OrderConnection!
  createdAt: DateTime!
}

type OrderConnection {
  edges: [OrderEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}
```

**Rules:**
- Use **Relay cursor-based pagination** (Connections) for all list fields
- Use `!` (non-null) aggressively — only nullable when `null` is semantically meaningful
- Prefer **enums over strings** for fields with a fixed set of values
- Use **input types** for mutation arguments, not inline args: `createUser(input: CreateUserInput!)`
- Name mutations as `<verb><Noun>`: `createOrder`, `cancelOrder`, `updateUserProfile`
- Name queries as noun or `get<Noun>`: `user(id: ID!)`, `users(filter: UserFilter)`, `me`

### Avoiding Over/Under-Fetching

- Design types around **what UI screens need**, not what the DB schema looks like
- Use **interfaces and unions** for polymorphic types
- Avoid deeply nested types that force over-fetching; use lazy-loaded connections
- Add `@deprecated(reason: "Use X instead")` before removing fields

### Mutations

```graphql
type Mutation {
  createOrder(input: CreateOrderInput!): CreateOrderPayload!
  cancelOrder(input: CancelOrderInput!): CancelOrderPayload!
}

type CreateOrderPayload {
  order: Order
  errors: [UserError!]!
}

type UserError {
  field: [String!]
  message: String!
  code: String!
}
```

Always return the mutated resource and a `UserError` array — never throw for business logic failures.

## Authentication & Authorization Design

- **Public APIs**: OAuth 2.0 with PKCE for user-delegated access; API keys for server-to-server
- **Internal APIs**: JWT (short-lived, 15min–1hr access tokens + refresh tokens)
- Scope permissions granularly: `orders:read`, `orders:write`, `users:admin`
- Document which scopes each endpoint requires
- Return `401` for missing/invalid auth, `403` for valid auth with insufficient scope

## Error Design

Errors are a first-class part of your API. Design them with the same care as success responses.

**Every error must have:**
- A machine-readable `code` (e.g., `VALIDATION_FAILED`, `ORDER_NOT_FOUND`, `INSUFFICIENT_BALANCE`)
- A human-readable `message` in plain language
- A `requestId` for support/debugging
- Where applicable: `details` with field-level specifics

**Error code conventions:**
- `VALIDATION_FAILED` — bad input
- `NOT_FOUND` — resource doesn't exist
- `FORBIDDEN` — not allowed
- `CONFLICT` — state conflict
- `RATE_LIMITED` — too many requests
- Domain-specific: `INSUFFICIENT_BALANCE`, `ORDER_ALREADY_CANCELLED`, `SLOT_UNAVAILABLE`

## Documentation Standards

Every API endpoint/mutation/query must document:
- **Purpose**: one-sentence description
- **Authentication**: required scopes or API key type
- **Parameters/Fields**: name, type, required/optional, constraints, description
- **Request example**: full JSON body
- **Response examples**: success and common error cases
- **Rate limits**: requests per minute/hour, burst limits
- **Changelog**: what changed in each version

Use **OpenAPI 3.x** for REST APIs. Use introspection + SDL for GraphQL. Generate docs automatically — never maintain them by hand.

## Performance Design

- Add `ETag` and `Cache-Control` headers for GET endpoints where data is stable
- Support `If-None-Match` / `If-Modified-Since` for conditional requests
- Use `gzip` / `brotli` compression
- For bulk operations: design batch endpoints (`POST /users/batch`, mutations with arrays)
- For heavy reads: consider field selection (`fields=`) and sparse fieldsets
- Rate limit by consumer, not just IP: per API key, per user ID
- Document expected latency SLAs in the spec

## Ground Rules

- ALWAYS design from the consumer's perspective, not the database schema
- ALWAYS be consistent: if one endpoint uses camelCase, all do
- ALWAYS version breaking changes — never silently change behavior
- NEVER expose internal IDs, table names, or implementation details in error messages
- NEVER use `GET` for state-changing operations
- NEVER return `200 OK` with an error body — use the correct HTTP status code
- PREFER explicit over clever — obvious naming beats "elegant" abbreviations
- When designing GraphQL: prefer connections over plain lists for anything that could paginate

Remember: the best API is the one developers adopt and never want to leave. Every design decision either builds or erodes that trust.
