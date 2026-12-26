# node-mysql-pool - ドキュメント

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 前提条件

- Node.js 20 以上
- MySQL 8.0 以上（`total()` は `COUNT(*) OVER()` ウィンドウ関数を使います。`total()` を使わなければ 5.7 でも動作します）
- `mysql2` ^3.14.1（dependency と peerDependency の両方に記載）

## インストール

### npm を使う

```bash
npm install @pardnchiu/mysql-pool
```

MySQL 8 のアカウントは既定で `caching_sha2_password` を使います。mysql2 3.26.0 以降で TLS を使わずにこのアカウントへログインすると、サーバーがパスワードをキャッシュ済みの場合を除き `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED` で失敗します。信頼できるネットワーク内では、その直前のリリースに固定できます。

```bash
npm install --save-exact mysql2@3.25.0
```

### ソースからビルドする

```bash
git clone https://github.com/pardnio/node-mysql-pool.git
cd node-mysql-pool
npm install
npm run build
```

ビルドすると CommonJS と `.d.ts` ファイルが `dist/` に出力されます。

## 設定

`init()` は次の順に両側の設定を決め、指定のない項目には既定値を使います。

| プール | 設定元（優先順位の高い順） |
|------|-------------------------------|
| 読み取り | `config.config` → `config.read` → `DB_READ_*` 環境変数 |
| 書き込み | `config.config` → `config.write` → `config.read` → `DB_WRITE_*` 環境変数 |

`database` が空の側にはプールが作成されず、その側へのクエリは `read connection is not available.` / `write connection is not available.` を投げます。

`mysql2` に渡されるのは `MySQLConfig` の 7 項目だけで、`ssl` などの他の項目は破棄されます。

### 環境変数

| 変数 | 必須 | 既定値 | 説明 |
|----------|----------|---------|-------------|
| `DB_READ_HOST` | いいえ | `localhost` | 読み取り側のホスト |
| `DB_READ_PORT` | いいえ | `3306` | 読み取り側のポート |
| `DB_READ_USER` | いいえ | `root` | 読み取り側のユーザー |
| `DB_READ_PASSWORD` | いいえ | `""` | 読み取り側のパスワード |
| `DB_READ_DATABASE` | 読み取りプールを使う場合 | `""` | 読み取り側のデータベース。空の場合、読み取りプールは作成されません |
| `DB_READ_CHARSET` | いいえ | `utf8mb4` | 読み取り側の文字セット |
| `DB_READ_CONNECTION` | いいえ | `4` | 読み取りプールの接続数の上限 |
| `DB_WRITE_HOST` | いいえ | `localhost` | 書き込み側のホスト |
| `DB_WRITE_PORT` | いいえ | `3306` | 書き込み側のポート |
| `DB_WRITE_USER` | いいえ | `root` | 書き込み側のユーザー |
| `DB_WRITE_PASSWORD` | いいえ | `""` | 書き込み側のパスワード |
| `DB_WRITE_DATABASE` | 書き込みプールを使う場合 | `""` | 書き込み側のデータベース。空の場合、書き込みプールは作成されません |
| `DB_WRITE_CHARSET` | いいえ | `utf8mb4` | 書き込み側の文字セット |
| `DB_WRITE_CONNECTION` | いいえ | `4` | 書き込みプールの接続数の上限 |

### 設定オブジェクト

```typescript
interface MySQLConfig {
  host?: string;            // 既定値 "localhost"
  port?: number;            // 既定値 3306
  user?: string;            // 既定値 "root"
  password?: string;        // 既定値 ""
  database?: string;        // 既定値 ""、空ならプールを作成しない
  charset?: string;         // 既定値 "utf8mb4"
  connectionLimit?: number; // 既定値 8
}
```

## 使い方

### 基本

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

async function main() {
  try {
    // DB_READ_* / DB_WRITE_* 環境変数で初期化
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

### 設定オブジェクトで初期化する

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

// 読み書きの分離
await MySQLPool.init({
  read: { host: "replica.local", user: "reader", password: "secret", database: "app" },
  write: { host: "primary.local", user: "writer", password: "secret", database: "app", connectionLimit: 4 },
});
```

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

// 両方のプールで同じ設定を使う
await MySQLPool.init({
  config: { host: "localhost", user: "root", password: "secret", database: "app" },
});
```

### 書き込み操作

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

try {
  // INSERT は insertId（なければ null）を返す
  const userId = await MySQLPool
    .table("users", "write")
    .insert({ name: "John Doe", email: "john@example.com" });

  // UPDATE では NOW() など許可リストの関数がそのまま SQL に入る
  const result = await MySQLPool
    .table("users", "write")
    .where("id", userId)
    .update({ name: "Jane Doe", updated_at: "NOW()" });
  console.log(result.affectedRows);

  // 列の値を増やす
  await MySQLPool
    .table("users", "write")
    .where("id", userId)
    .increase("login_count", 1)
    .update();

  // UPSERT：updateData を省略すると VALUES() ですべての列を更新
  await MySQLPool
    .table("users", "write")
    .upsert({ email: "john@example.com", name: "John Doe" });

  // UPSERT：キー重複時の更新内容を指定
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

### 応用：JOIN とページ分割の総件数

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

`total()` を使うと、クエリはサブクエリ `AS data` として包まれ、`orderBy()` は外側のクエリに適用されます。そのため、`orders.id` ではなくサブクエリが出力する列名（`id` など）で並べ替えます。並べ替える列は `select()` に含める必要があり、選択する列の名前は重複できません。

### 生 SQL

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

## API リファレンス

### エクスポート

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";   // 名前付きエクスポート
import MySQLPool from "@pardnchiu/mysql-pool";       // デフォルトエクスポート
```

パッケージは CommonJS です。ネイティブの ES モジュールでは名前付きエクスポートを使ってください。その場合、デフォルトインポートで得られるのはクラスではなくモジュールオブジェクト全体です。

`MySQLPool` は static メンバーと private コンストラクターだけを持つクラスです。ビルダーの状態は static フィールドにあるため、状態をリセットする `table()` からすべてのチェーンを始める必要があります。

### ライフサイクル

| メソッド | シグネチャ | 説明 |
|--------|-----------|-------------|
| `init` | `init(config?: Record<string, MySQLConfig>): Promise<void>` | 読み取りと書き込みのプールを作成し、それぞれ接続を 1 本取得して確認します。失敗すると記録してから投げ直します。既存のプールは閉じられないため、再び呼ぶ前に `close()` を実行します |
| `close` | `close(): Promise<void>` | 両方のプールを閉じて参照を消します。`SIGINT`/`SIGTERM` を受け取ると、`process.exit(0)` の前に自動で呼ばれます |

### クエリの組み立て

| メソッド | シグネチャ | 説明 |
|--------|-----------|-------------|
| `table` | `table(tableName: string, target?: "read" \| "write"): typeof MySQLPool` | ビルダーをリセットし、テーブルと `get()` が使うプールを設定します。既定は `"read"` |
| `select` | `select(...fields: string[]): typeof MySQLPool` | 列を設定します。`.`、`(`、`)` を含む列名はバッククォートで囲まれないため、`COUNT(*) AS c` と書けます |
| `where` | `where(column: string, operator: any, value?: any): typeof MySQLPool` | `AND` 条件を追加します。2 引数の場合は `=` です。大文字の `LIKE` は値の前後に `%` を付け、大文字の `IN` は空でない配列を受け取ります |
| `innerJoin` | `innerJoin(table: string, first: string, operator: string, second?: string): typeof MySQLPool` | `INNER JOIN`。3 引数の場合、3 番目が `second` になり、演算子は `=` です |
| `leftJoin` | `innerJoin` と同じ | `LEFT JOIN` |
| `rightJoin` | `innerJoin` と同じ | `RIGHT JOIN` |
| `orderBy` | `orderBy(column: string, direction?: "ASC" \| "DESC" \| "asc" \| "desc"): typeof MySQLPool` | 並べ替えを追加します。既定は `ASC`。不正な方向は記録して無視します |
| `limit` | `limit(num: number): typeof MySQLPool` | `LIMIT` を設定します |
| `offset` | `offset(num: number): typeof MySQLPool` | `OFFSET` を設定します。`limit()` が必要です |
| `total` | `total(): typeof MySQLPool` | すべての行に `total` 列を追加します（`COUNT(*) OVER()`） |
| `increase` | `increase(target: string, number?: number): typeof MySQLPool` | `update()` に `target = target + number` を追加します。既定は `1` |

`where` と JOIN メソッドの `operator` はそのまま SQL に書き込まれます。コード内の固定値だけを渡し、ユーザー入力は渡さないでください。

### 実行

| メソッド | シグネチャ | 説明 |
|--------|-----------|-------------|
| `get` | `get<T = any>(): Promise<T[]>` | `table()` で選んだプールで `SELECT` を実行します |
| `insert` | `insert(data: Record<string, any>): Promise<number \| null>` | 書き込みプールで `INSERT` を実行し、`insertId` または `null` を返します |
| `update` | `update(data?: Record<string, any>): Promise<ResultSetHeader>` | 書き込みプールで `UPDATE` を実行し、`data` と `increase()` の SET 句を合わせます。`where()` がない場合はすべての行を更新します |
| `upsert` | `upsert(data: Record<string, any>, updateData?: Record<string, any> \| string): Promise<number \| null>` | `INSERT ... ON DUPLICATE KEY UPDATE`。`updateData` が文字列の場合はそのまま UPDATE 句として使い、省略した場合は `VALUES()` ですべての列を更新します |
| `query` | `query<T = any>(query: string, params?: any[], target?: "read" \| "write"): Promise<T>` | 基盤となる実行メソッドです。`target` を省略すると `table()` で指定したプールを使い、20ms を超えると `[Slow Query: Nms] [SQL]` を出力します |
| `read` | `read<T = any>(query: string, params?: any[]): Promise<T>` | 読み取りプールで生 SQL を実行します |
| `write` | `write<T = any>(query: string, params?: any[]): Promise<T>` | 書き込みプールで生 SQL を実行します |

`table()` を呼ばずに `get`/`insert`/`update`/`upsert` を呼ぶと、`Table not set, ... aborted.` を投げます。

### 対応する MySQL 関数

`update()` と `upsert()` では、値が次のいずれかと一致する場合（大文字と小文字は区別しない）、そのまま SQL に書き込まれます。それ以外の値はすべてパラメーターとしてバインドされます。

`NOW()`, `CURRENT_TIMESTAMP`, `UUID()`, `RAND()`, `CURDATE()`, `CURTIME()`, `UNIX_TIMESTAMP()`, `UTC_TIMESTAMP()`, `SYSDATE()`, `LOCALTIME()`, `LOCALTIMESTAMP()`, `PI()`, `DATABASE()`, `USER()`, `VERSION()`

`insert()` には許可リストが適用されず、すべての値がパラメーターとしてバインドされます。

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
