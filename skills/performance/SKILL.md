---
name: performance
description: Profile and optimize slow code — algorithmic complexity, caching, lazy loading, and bundle size. Use this skill when asked to speed up, optimize, or reduce resource usage of code.
license: MIT
metadata:
  author: Walnut AI
  version: 1.0.0
allowed-tools: Read Write Edit Glob Grep Bash
---

This skill guides systematic performance analysis and optimization. The goal is to find and fix real bottlenecks — not to optimize speculatively, but to measure first, then improve with precision.

The user provides slow code, a performance complaint, a profiling result, or a codebase to analyze. They may know the problem ("queries are slow", "bundle is too big", "page loads take 4s") or need help identifying where to look.

## Performance Philosophy

**Measure before you optimize.** Intuition about what's slow is wrong more than half the time. The fastest code you can write is code that doesn't run — but you need data to know what not to run.

The golden rule: **profile → identify bottleneck → fix → measure again**.

**CRITICAL**: Never optimize without a benchmark. If you can't show a before/after number, you don't know you made it faster.

## Step 1: Profile First

Before changing anything, establish where time is actually spent.

### Backend / Node.js profiling
```bash
# Node.js built-in profiler
node --prof app.js
node --prof-process isolate-*.log > profile.txt

# Clinic.js (flamegraph, bubble charts)
npx clinic flame -- node server.js
npx clinic doctor -- node server.js

# V8 sampling profiler via --inspect
node --inspect app.js  # then open chrome://inspect
```

### Database query analysis
```sql
-- PostgreSQL: explain the query plan
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) 
  SELECT * FROM orders WHERE user_id = 123 ORDER BY created_at DESC LIMIT 20;

-- Look for: Seq Scan on large tables, high actual rows vs estimated rows,
-- high buffers hit/read, nested loop joins on large datasets
```

### Frontend profiling
- Chrome DevTools Performance tab → record, look at Long Tasks and Main Thread work
- Lighthouse → Performance score, Core Web Vitals (LCP, FID, CLS, INP)
- React DevTools Profiler → component render time, unnecessary renders
- `performance.mark()` / `performance.measure()` for custom timing

## Algorithmic Complexity

The highest-impact optimization is always choosing the right algorithm.

### Common complexity traps

**O(n²) — nested loops over the same collection:**
```typescript
// O(n²) — for each user, scan all tags
function getUsersWithTag(users: User[], tag: string): User[] {
  return users.filter(user => 
    user.tags.some(t => t === tag)  // inner scan of tags per user
  );
}

// O(n) — pre-index tags to a Set
function getUsersWithTag(users: User[], tag: string): User[] {
  return users.filter(user => user.tagSet.has(tag));
}
// Preprocessing: users.forEach(u => u.tagSet = new Set(u.tags))
```

**Repeated linear search instead of hash lookup:**
```typescript
// O(n) per lookup — O(n²) total for n lookups
function enrichOrders(orders: Order[], users: User[]): EnrichedOrder[] {
  return orders.map(order => ({
    ...order,
    user: users.find(u => u.id === order.userId), // O(n) each time
  }));
}

// O(1) per lookup — build a Map first
function enrichOrders(orders: Order[], users: User[]): EnrichedOrder[] {
  const userById = new Map(users.map(u => [u.id, u]));
  return orders.map(order => ({
    ...order,
    user: userById.get(order.userId),
  }));
}
```

**Sorting when a partial sort or heap would do:**
```typescript
// O(n log n) — sort everything to get top 5
const top5 = items.sort((a, b) => b.score - a.score).slice(0, 5);

// O(n) — single pass for top-k using a min-heap or simple scan
// For small k, a single pass with a k-size buffer is faster
```

## Database Performance

Database queries are the most common performance bottleneck in web applications.

### N+1 Query Problem
```typescript
// N+1: 1 query for orders + 1 per order for user
const orders = await Order.findAll();
for (const order of orders) {
  order.user = await User.findById(order.userId); // N queries!
}

// Fix: JOIN or eager load
const orders = await Order.findAll({ include: [{ model: User }] });
// Or: batch with WHERE IN
const userIds = orders.map(o => o.userId);
const users = await User.findAll({ where: { id: userIds } });
const userMap = new Map(users.map(u => [u.id, u]));
orders.forEach(o => { o.user = userMap.get(o.userId); });
```

### Missing indexes
```sql
-- Before: Seq Scan on 1M row table
EXPLAIN SELECT * FROM orders WHERE user_id = 123;
-- "Seq Scan on orders  (cost=0.00..24853.00 rows=47 width=234)"

-- Add index
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders(user_id);

-- After: Index Scan
-- "Index Scan using idx_orders_user_id on orders  (cost=0.43..186.93)"
```

### Over-fetching
```sql
-- Bad: SELECT * pulls all columns including large TEXT/JSONB fields
SELECT * FROM products WHERE category_id = 5;

-- Good: select only what you need
SELECT id, name, price, stock FROM products WHERE category_id = 5;
```

### Pagination
```sql
-- Bad: OFFSET pagination is O(n) — slow on large offsets
SELECT * FROM orders ORDER BY created_at DESC LIMIT 20 OFFSET 10000;

-- Good: keyset/cursor pagination is O(log n) with an index
SELECT * FROM orders 
WHERE created_at < '2024-01-15T10:30:00Z'
ORDER BY created_at DESC 
LIMIT 20;
```

## Caching

Cache expensive computations whose inputs change rarely.

### Memoization (function-level)
```typescript
// Memoize pure expensive computations
function memoize<T>(fn: (...args: any[]) => T): (...args: any[]) => T {
  const cache = new Map<string, T>();
  return (...args) => {
    const key = JSON.stringify(args);
    if (!cache.has(key)) cache.set(key, fn(...args));
    return cache.get(key)!;
  };
}

const expensiveCalc = memoize(rawExpensiveCalculation);
```

### Application-level cache (Redis/memory)
```typescript
async function getUserProfile(userId: string): Promise<UserProfile> {
  const cacheKey = `user:${userId}:profile`;
  
  const cached = await redis.get(cacheKey);
  if (cached) return JSON.parse(cached);
  
  const profile = await db.users.findById(userId);
  await redis.setex(cacheKey, 300, JSON.stringify(profile)); // 5-minute TTL
  return profile;
}
```

### Cache invalidation strategies
- **TTL (time-to-live)**: expire after N seconds — simple, stale for up to TTL
- **Write-through**: update cache on every write — fresh, adds write latency
- **Cache-aside**: check cache first, populate on miss — most common
- **Event-driven invalidation**: invalidate on specific events — freshest, most complex

## Frontend Performance

### Bundle size
```bash
# Analyze bundle
npx webpack-bundle-analyzer stats.json
# or
npx vite-bundle-visualizer

# Check what a package costs before importing
npx bundlephobia <package-name>
```

```typescript
// Bad: import entire library
import _ from 'lodash';
const sorted = _.sortBy(users, 'name');

// Good: named import (tree-shakeable)
import { sortBy } from 'lodash-es';
const sorted = sortBy(users, 'name');

// Better: native (no import cost)
const sorted = [...users].sort((a, b) => a.name.localeCompare(b.name));
```

### Code splitting and lazy loading
```typescript
// Bad: import everything upfront
import { HeavyChart } from './HeavyChart';
import { PDFViewer } from './PDFViewer';

// Good: lazy-load on demand
const HeavyChart = lazy(() => import('./HeavyChart'));
const PDFViewer = lazy(() => import('./PDFViewer'));
```

### React-specific
```typescript
// Prevent unnecessary re-renders
const UserCard = memo(({ user }: { user: User }) => <div>{user.name}</div>);

// Memoize expensive calculations
const sortedUsers = useMemo(
  () => [...users].sort((a, b) => a.name.localeCompare(b.name)),
  [users]
);

// Stable callbacks
const handleDelete = useCallback(
  (id: string) => dispatch(deleteUser(id)),
  [dispatch]
);

// Virtualize long lists — never render 10,000 DOM nodes
import { VirtualList } from '@tanstack/react-virtual';
```

### Image optimization
```html
<!-- Lazy load images below the fold -->
<img src="photo.jpg" loading="lazy" width="800" height="600" alt="...">

<!-- Serve modern formats with fallback -->
<picture>
  <source srcset="photo.avif" type="image/avif">
  <source srcset="photo.webp" type="image/webp">
  <img src="photo.jpg" alt="...">
</picture>
```

## Memory Performance

### Common memory leaks
```typescript
// Leak: event listeners never removed
class Component {
  mount() {
    window.addEventListener('resize', this.handleResize); // registered...
  }
  // ...but never removed!
}

// Fix: cleanup
class Component {
  mount() { window.addEventListener('resize', this.handleResize); }
  unmount() { window.removeEventListener('resize', this.handleResize); }
}

// Leak: closures capturing large objects
function setup() {
  const hugeData = loadGigabyteFile(); // captured in closure forever
  return () => hugeData.slice(0, 1);
}

// Fix: extract only what's needed
function setup() {
  const hugeData = loadGigabyteFile();
  const needed = hugeData.slice(0, 1); // extract what's needed
  return () => needed; // closure captures only the small piece
}
```

## Output Format

When analyzing performance:
1. **Identified bottleneck** — where is time/memory actually being spent?
2. **Root cause** — why is it slow? (O(n²)? missing index? unnecessary network call?)
3. **Fix** — the concrete change, with before/after code
4. **Expected impact** — what should improve and by roughly how much?
5. **How to verify** — the command or measurement to confirm the improvement

## Ground Rules

- ALWAYS measure before optimizing — no speculative improvements
- ALWAYS show before/after code when changing an algorithm
- NEVER optimize code that isn't on the critical path — 90% of code doesn't matter for performance
- NEVER sacrifice readability for micro-optimizations (saving 1ms on code that runs once a day)
- PREFER database-level fixes (indexes, query rewrites) over application-level workarounds
- PREFER eliminating work over making the same work faster
- PREFER caching with clear TTLs and invalidation strategy over blind in-memory caches
- When given a slow query: run `EXPLAIN ANALYZE` before suggesting any fix — never guess

Remember: the fastest code is code that doesn't run. The second fastest is code that runs once with the right algorithm.
