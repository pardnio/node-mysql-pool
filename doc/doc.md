# node-mysql-pool - Documentation

Last updated: 2026-12-26

> Back to [README](../README.md)

## Prerequisites

- Node.js 20 or higher
- MySQL 8.0 or higher (`total()` relies on the `COUNT(*) OVER()` window function; 5.7 works if you skip `total()`)
- `mysql2` ^3.14.1 (listed as both a dependency and a peerDependency)

## Installation

### Using npm

```bash
npm install @pardnchiu/mysql-pool
```

MySQL 8 accounts use `caching_sha2_password` by default. With mysql2 3.26.0 or later, logging in to such an account without TLS fails with `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED` unless the server already has the password cached. On a trusted network, pin the last earlier release:

```bash
npm install --save-exact mysql2@3.25.0
```

### From Source

```bash
git clone https://github.com/pardnio/node-mysql-pool.git
cd node-mysql-pool
npm install
npm run build
```

The build outputs CommonJS and `.d.ts` files to `dist/`.

## Configuration

`init()` resolves each side's config in the order below; missing fields fall back to defaults:

| Pool | Config source (highest first) |
|------|-------------------------------|
| Read | `config.config` → `config.read` → `DB_READ_*` env vars |
| Write | `config.config` → `config.write` → `config.read` → `DB_WRITE_*` env vars |

A side with an empty `database` creates no pool; querying it throws `read connection is not available.` / `write connection is not available.`.

Only the seven `MySQLConfig` fields reach `mysql2`; any other field, such as `ssl`, is dropped.

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DB_READ_HOST` | No | `localhost` | Read host |
| `DB_READ_PORT` | No | `3306` | Read port |
| `DB_READ_USER` | No | `root` | Read user |
| `DB_READ_PASSWORD` | No | `""` | Read password |
| `DB_READ_DATABASE` | To enable read pool | `""` | Read database; empty skips the read pool |
| `DB_READ_CHARSET` | No | `utf8mb4` | Read charset |
| `DB_READ_CONNECTION` | No | `4` | Read pool connection limit |
| `DB_WRITE_HOST` | No | `localhost` | Write host |
| `DB_WRITE_PORT` | No | `3306` | Write port |
| `DB_WRITE_USER` | No | `root` | Write user |
| `DB_WRITE_PASSWORD` | No | `""` | Write password |
| `DB_WRITE_DATABASE` | To enable write pool | `""` | Write database; empty skips the write pool |
| `DB_WRITE_CHARSET` | No | `utf8mb4` | Write charset |
| `DB_WRITE_CONNECTION` | No | `4` | Write pool connection limit |

### Config Object

```typescript
interface MySQLConfig {
  host?: string;            // default "localhost"
  port?: number;            // default 3306
  user?: string;            // default "root"
  password?: string;        // default ""
  database?: string;        // default "", empty skips the pool
  charset?: string;         // default "utf8mb4"
  connectionLimit?: number; // default 8
}
```

## Usage

### Basic

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

async function main() {
  try {
    // Initialize from DB_READ_* / DB_WRITE_* env vars
    await MySQLPool.init();

    const users = await MySQLPool
      .table("users")
      .where("status", "active")
      .get();

    console.log(users);
  } catch (err) {
    console.error("query failed:", err);
  } finally {
    await MySQLPool.close();
  }
}

main();
```

### Initialize with a Config Object

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

// Read-write split
await MySQLPool.init({
  read: { host: "replica.local", user: "reader", password: "secret", database: "app" },
  write: { host: "primary.local", user: "writer", password: "secret", database: "app", connectionLimit: 4 },
});
```

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

// One config shared by both pools
await MySQLPool.init({
  config: { host: "localhost", user: "root", password: "secret", database: "app" },
});
```

### Write Operations

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

try {
  // INSERT returns insertId (or null)
  const userId = await MySQLPool
    .table("users", "write")
    .insert({ name: "John Doe", email: "john@example.com" });

  // UPDATE inlines allowlisted functions such as NOW()
  const result = await MySQLPool
    .table("users", "write")
    .where("id", userId)
    .update({ name: "Jane Doe", updated_at: "NOW()" });
  console.log(result.affectedRows);

  // Increment a column
  await MySQLPool
    .table("users", "write")
    .where("id", userId)
    .increase("login_count", 1)
    .update();

  // UPSERT without updateData updates every column via VALUES()
  await MySQLPool
    .table("users", "write")
    .upsert({ email: "john@example.com", name: "John Doe" });

  // UPSERT with explicit duplicate-key update data
  await MySQLPool
    .table("users", "write")
    .upsert(
      { email: "john@example.com", name: "John Doe" },
      { updated_at: "NOW()" }
    );
} catch (err) {
  console.error("write failed:", err);
}
```

### Advanced: Joins and Pagination Total

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

interface OrderRow {
  total: number;
  id: number;
  name: string;
  title: string;
}

const page = 1;
const perPage = 10;

try {
  const rows = await MySQLPool
    .table("orders")
    .select("orders.id", "users.name", "products.title")
    .innerJoin("users", "orders.user_id", "users.id")
    .leftJoin("order_items", "orders.id", "order_items.order_id")
    .leftJoin("products", "order_items.product_id", "products.id")
    .where("orders.status", "completed")
    .where("orders.created_at", ">", "2025-01-01")
    .total()
    .orderBy("id", "DESC")
    .limit(perPage)
    .offset((page - 1) * perPage)
    .get<OrderRow>();

  console.log(`total: ${rows[0]?.total ?? 0}`);
} catch (err) {
  console.error("query failed:", err);
}
```

With `total()`, the query is wrapped as a subquery `AS data` and `orderBy()` applies to the outer query, so sort by the subquery's output column name (such as `id`), not `orders.id`. The sort column must be in `select()`, and the selected columns must have distinct names.

### Raw SQL

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";
import type { ResultSetHeader } from "mysql2/promise";

try {
  const rows = await MySQLPool.read<{ total: number }[]>(
    "SELECT COUNT(*) AS total FROM users WHERE status = ?",
    ["active"]
  );

  const header = await MySQLPool.write<ResultSetHeader>(
    "UPDATE users SET last_login = NOW() WHERE id = ?",
    [1]
  );

  console.log(rows[0].total, header.affectedRows);
} catch (err) {
  console.error("raw query failed:", err);
}
```

## API Reference

### Exports

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";   // named export
import MySQLPool from "@pardnchiu/mysql-pool";       // default export
```

The package is CommonJS. In native ES modules, use the named export; there the default import is the whole module object, not the class.

`MySQLPool` is a class with only static members and a private constructor. Builder state lives in static fields, so every chain must start with `table()` to reset it.

### Lifecycle

| Method | Signature | Description |
|--------|-----------|-------------|
| `init` | `init(config?: Record<string, MySQLConfig>): Promise<void>` | Creates the read and write pools and checks out one connection from each to verify them; logs and rethrows on failure; call `close()` before calling it again, because existing pools are not ended |
| `close` | `close(): Promise<void>` | Ends and clears both pools; called automatically on `SIGINT`/`SIGTERM` before `process.exit(0)` |

### Query Building

| Method | Signature | Description |
|--------|-----------|-------------|
| `table` | `table(tableName: string, target?: "read" \| "write"): typeof MySQLPool` | Resets the builder and sets the table and the pool used by `get()`, default `"read"` |
| `select` | `select(...fields: string[]): typeof MySQLPool` | Sets columns; fields containing `.`, `(`, or `)` are not backtick-quoted, so `COUNT(*) AS c` works |
| `where` | `where(column: string, operator: any, value?: any): typeof MySQLPool` | Adds an `AND` condition; two arguments imply `=`; uppercase `LIKE` wraps the value in `%`; uppercase `IN` takes a non-empty array |
| `innerJoin` | `innerJoin(table: string, first: string, operator: string, second?: string): typeof MySQLPool` | `INNER JOIN`; with three arguments the third is `second` and the operator is `=` |
| `leftJoin` | Same as `innerJoin` | `LEFT JOIN` |
| `rightJoin` | Same as `innerJoin` | `RIGHT JOIN` |
| `orderBy` | `orderBy(column: string, direction?: "ASC" \| "DESC" \| "asc" \| "desc"): typeof MySQLPool` | Adds a sort, default `ASC`; logs and skips an invalid direction |
| `limit` | `limit(num: number): typeof MySQLPool` | Sets `LIMIT` |
| `offset` | `offset(num: number): typeof MySQLPool` | Sets `OFFSET`; needs `limit()` |
| `total` | `total(): typeof MySQLPool` | Adds a `total` column to every row (`COUNT(*) OVER()`) |
| `increase` | `increase(target: string, number?: number): typeof MySQLPool` | Adds `target = target + number` to `update()`, default `1` |

The `operator` of `where` and the join methods is written into SQL verbatim; pass only fixed values from code, never user input.

### Execution

| Method | Signature | Description |
|--------|-----------|-------------|
| `get` | `get<T = any>(): Promise<T[]>` | Runs `SELECT` on the pool chosen by `table()` |
| `insert` | `insert(data: Record<string, any>): Promise<number \| null>` | Runs `INSERT` on the write pool and returns `insertId`, or `null` |
| `update` | `update(data?: Record<string, any>): Promise<ResultSetHeader>` | Runs `UPDATE` on the write pool, merging `data` with `increase()` SET clauses; without `where()` it updates every row |
| `upsert` | `upsert(data: Record<string, any>, updateData?: Record<string, any> \| string): Promise<number \| null>` | `INSERT ... ON DUPLICATE KEY UPDATE`; a string `updateData` is used as the raw UPDATE clause, and omitting it updates every column via `VALUES()` |
| `query` | `query<T = any>(query: string, params?: any[], target?: "read" \| "write"): Promise<T>` | Underlying executor; without `target` it uses the pool from `table()`, and logs `[Slow Query: Nms] [SQL]` above 20ms |
| `read` | `read<T = any>(query: string, params?: any[]): Promise<T>` | Runs raw SQL on the read pool |
| `write` | `write<T = any>(query: string, params?: any[]): Promise<T>` | Runs raw SQL on the write pool |

Calling `get`/`insert`/`update`/`upsert` without `table()` throws `Table not set, ... aborted.`.

### Supported MySQL Functions

In `update()` and `upsert()`, a value equal (case-insensitive) to any of the following is inlined into SQL; every other value is bound as a parameter:

`NOW()`, `CURRENT_TIMESTAMP`, `UUID()`, `RAND()`, `CURDATE()`, `CURTIME()`, `UNIX_TIMESTAMP()`, `UTC_TIMESTAMP()`, `SYSDATE()`, `LOCALTIME()`, `LOCALTIMESTAMP()`, `PI()`, `DATABASE()`, `USER()`, `VERSION()`

`insert()` does not apply the allowlist; all values are bound as parameters.

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
