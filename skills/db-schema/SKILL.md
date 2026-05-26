---
name: db-schema
description: Design normalized database schemas, write migrations, and advise on indexing and query patterns. Use this skill when asked to design, review, or evolve a database schema.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides designing production-quality relational database schemas that are normalized, performant, and easy to evolve. The goal is a schema that handles today's requirements cleanly while remaining maintainable as the application grows.

The user provides a domain description, existing schema to review, or a feature requirement. They may specify a database (PostgreSQL, MySQL, SQLite) or ORM (Prisma, TypeORM, SQLAlchemy, Drizzle).

## Schema Design Philosophy

A great database schema is **a contract with your data**. It should:
- Enforce invariants at the database level, not just in application code
- Make invalid states unrepresentable through constraints
- Support the access patterns the application actually needs
- Be evolvable — migrations should be possible without downtime

**CRITICAL**: Never design a schema by copying application code structure. Model the *domain*, not the UI or API.

## Normalization

Start normalized. Denormalize only with measured evidence of a performance problem.

### Normal Forms in Practice

**1NF** — Each column holds atomic values, each row is unique:
```sql
-- Bad: comma-separated values in a column
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  tags VARCHAR(500) -- "admin,editor,viewer"
);

-- Good: separate table
CREATE TABLE user_tags (
  user_id INTEGER REFERENCES users(id),
  tag VARCHAR(50) NOT NULL,
  PRIMARY KEY (user_id, tag)
);
```

**2NF** — Every non-key column depends on the entire primary key (no partial dependencies):
```sql
-- Bad: order_items stores product_name which depends only on product_id
CREATE TABLE order_items (
  order_id INTEGER,
  product_id INTEGER,
  product_name VARCHAR(200), -- depends only on product_id, not the composite key
  quantity INTEGER,
  PRIMARY KEY (order_id, product_id)
);

-- Good: product_name belongs in products table
CREATE TABLE order_items (
  order_id INTEGER REFERENCES orders(id),
  product_id INTEGER REFERENCES products(id),
  quantity INTEGER NOT NULL,
  unit_price NUMERIC(10,2) NOT NULL, -- snapshot at time of purchase — intentional denorm
  PRIMARY KEY (order_id, product_id)
);
```

**3NF** — No transitive dependencies (non-key columns depend only on the key):
```sql
-- Bad: zip_code determines city and state (transitive dependency)
CREATE TABLE addresses (
  id SERIAL PRIMARY KEY,
  street VARCHAR(200),
  zip_code VARCHAR(10),
  city VARCHAR(100),    -- depends on zip_code, not id
  state VARCHAR(2)      -- depends on zip_code, not id
);

-- Good: separate zip codes or store all three independently
CREATE TABLE addresses (
  id SERIAL PRIMARY KEY,
  street VARCHAR(200),
  city VARCHAR(100),
  state VARCHAR(2),
  zip_code VARCHAR(10)
);
```

## Column Design

### Data Types

Choose the most restrictive type that fits the domain:

```sql
-- IDs
id BIGSERIAL PRIMARY KEY              -- auto-increment (PostgreSQL)
id UUID PRIMARY KEY DEFAULT gen_random_uuid()  -- UUID for distributed systems

-- Text
name VARCHAR(100) NOT NULL            -- bounded string
description TEXT                      -- unbounded text
status VARCHAR(20) NOT NULL           -- short enum-like string (or use DB enum)
email CITEXT NOT NULL UNIQUE          -- case-insensitive text (PostgreSQL)

-- Numbers
price NUMERIC(10, 2) NOT NULL         -- exact decimal for money
ratio DOUBLE PRECISION                -- IEEE float for scientific
count INTEGER NOT NULL DEFAULT 0      -- whole numbers

-- Booleans
is_active BOOLEAN NOT NULL DEFAULT TRUE

-- Timestamps
created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()   -- with timezone, always
updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
deleted_at TIMESTAMPTZ                          -- NULL = not deleted (soft delete)

-- JSON (use sparingly)
metadata JSONB                        -- JSONB over JSON for indexing support
```

### Constraints

Enforce data integrity at the database level:

```sql
CREATE TABLE products (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  sku VARCHAR(50) NOT NULL UNIQUE,
  price NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
  stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
  status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'archived')),
  category_id BIGINT NOT NULL REFERENCES categories(id) ON DELETE RESTRICT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Constraint rules:**
- `NOT NULL` by default — nullable columns should be deliberate
- `UNIQUE` on natural keys (email, SKU, slug, username)
- `CHECK` for domain constraints (price >= 0, status IN (...))
- `REFERENCES` with explicit `ON DELETE` behavior (`RESTRICT`, `CASCADE`, or `SET NULL`)
- `DEFAULT` for columns with sensible defaults

### Naming Conventions

Consistency matters. Pick one style and apply it everywhere:

```sql
-- Tables: plural snake_case
users, order_items, product_categories

-- Columns: snake_case
first_name, created_at, is_active

-- Primary key: always id
id BIGSERIAL PRIMARY KEY

-- Foreign keys: <table_singular>_id
user_id, order_id, product_id

-- Boolean columns: is_ or has_ prefix
is_active, has_paid, is_verified

-- Timestamp columns: _at suffix
created_at, updated_at, deleted_at, published_at

-- Indexes: idx_<table>_<columns>
idx_users_email, idx_orders_user_id_created_at

-- Unique constraints: uq_<table>_<columns>
uq_users_email, uq_products_sku
```

## Relationships

### One-to-Many
```sql
-- A user has many orders
CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  status VARCHAR(20) NOT NULL DEFAULT 'pending',
  total NUMERIC(10, 2) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Many-to-Many
```sql
-- Users can have many roles, roles can be assigned to many users
CREATE TABLE user_roles (
  user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role_id BIGINT NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
  granted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  granted_by BIGINT REFERENCES users(id),
  PRIMARY KEY (user_id, role_id)
);
```

### Self-Referential (Hierarchical)
```sql
-- Category tree
CREATE TABLE categories (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  parent_id BIGINT REFERENCES categories(id) ON DELETE RESTRICT,
  path LTREE  -- PostgreSQL ltree for efficient tree queries
);
```

## Indexing Strategy

Indexes speed up reads and slow down writes. Add them surgically.

### Always index
```sql
-- Foreign keys (not automatic in PostgreSQL)
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);

-- Columns frequently filtered on
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_products_status ON products(status) WHERE status = 'active'; -- partial index

-- Columns used in ORDER BY with LIMIT
CREATE INDEX idx_posts_created_at_desc ON posts(created_at DESC);
```

### Composite indexes
```sql
-- Column order matters: most selective first, matches WHERE clause order
CREATE INDEX idx_orders_user_id_status ON orders(user_id, status);
CREATE INDEX idx_orders_user_id_created_at ON orders(user_id, created_at DESC);
```

### Specialized indexes
```sql
-- Full-text search
CREATE INDEX idx_products_search ON products USING GIN(to_tsvector('english', name || ' ' || description));

-- JSONB queries
CREATE INDEX idx_users_metadata_plan ON users USING GIN(metadata);

-- Case-insensitive lookups
CREATE INDEX idx_users_email_lower ON users(LOWER(email));
```

### When NOT to index
- Columns with very low cardinality (boolean flags on large tables rarely benefit)
- Columns that are almost never queried
- Small tables (under ~1000 rows — full scan is faster)
- Every column "just in case" — indexes have a write cost

## Migrations

Write migrations that are safe to run in production:

```sql
-- Good migration: additive, backwards-compatible
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- Add NOT NULL with a default (safe)
ALTER TABLE users ADD COLUMN is_verified BOOLEAN NOT NULL DEFAULT FALSE;

-- Rename a column (requires two migrations + code change in between)
-- Migration 1: add new column
ALTER TABLE users ADD COLUMN display_name VARCHAR(100);
-- Deploy code that writes to both old and new column
-- Migration 2: backfill + drop old column
UPDATE users SET display_name = full_name WHERE display_name IS NULL;
ALTER TABLE users DROP COLUMN full_name;

-- Add index without locking (PostgreSQL)
CREATE INDEX CONCURRENTLY idx_orders_created_at ON orders(created_at);

-- Add constraint safely
ALTER TABLE products ADD CONSTRAINT chk_price_positive CHECK (price >= 0) NOT VALID;
ALTER TABLE products VALIDATE CONSTRAINT chk_price_positive;
```

**Migration rules:**
- NEVER rename or drop columns without a multi-step deploy
- ALWAYS use `CREATE INDEX CONCURRENTLY` for adding indexes to large tables
- ALWAYS make migrations reversible (write `up` and `down`)
- NEVER modify enum values in place — add new type, migrate, remove old

## Soft Delete Pattern

```sql
-- Add soft delete support
ALTER TABLE posts ADD COLUMN deleted_at TIMESTAMPTZ;

-- Query active records
SELECT * FROM posts WHERE deleted_at IS NULL;

-- Partial unique index respects soft deletes
CREATE UNIQUE INDEX uq_posts_slug_active ON posts(slug) WHERE deleted_at IS NULL;
```

## Audit Trail Pattern

```sql
CREATE TABLE audit_log (
  id BIGSERIAL PRIMARY KEY,
  table_name VARCHAR(50) NOT NULL,
  record_id BIGINT NOT NULL,
  operation VARCHAR(10) NOT NULL CHECK (operation IN ('INSERT', 'UPDATE', 'DELETE')),
  old_data JSONB,
  new_data JSONB,
  changed_by BIGINT REFERENCES users(id),
  changed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_audit_log_table_record ON audit_log(table_name, record_id);
CREATE INDEX idx_audit_log_changed_at ON audit_log(changed_at DESC);
```

## Ground Rules

- ALWAYS enforce constraints at the database level, not just the application level
- ALWAYS use `TIMESTAMPTZ` (not `TIMESTAMP`) to avoid timezone bugs
- ALWAYS add `NOT NULL` by default — nullable columns require a deliberate reason
- ALWAYS index foreign key columns (PostgreSQL does not do this automatically)
- NEVER store money as FLOAT — use `NUMERIC(precision, scale)`
- NEVER use `TEXT` for columns with known maximum lengths — use `VARCHAR(n)`
- NEVER put application logic in the database (stored procedures for complex transforms)
- PREFER `BIGINT` over `INTEGER` for primary keys in production systems
- PREFER surrogate keys (serial/UUID) over natural keys for primary keys
- When reviewing an existing schema: look for missing constraints, wrong types, missing indexes on FKs, and nullable columns that should be required

Remember: the schema is the foundation everything else is built on. Get it right before optimizing.
