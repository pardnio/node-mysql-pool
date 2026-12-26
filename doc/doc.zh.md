# node-mysql-pool - 技術文件

最後更新：2026-12-26

> 返回 [README](./README.zh.md)

## 前置需求

- Node.js 20 以上
- MySQL 8.0 以上（`total()` 依賴 `COUNT(*) OVER()` 視窗函式；不使用 `total()` 時 5.7 亦可）
- `mysql2` ^3.14.1（已列為 dependency 與 peerDependency）

## 安裝

### 使用 npm

```bash
npm install @pardnchiu/mysql-pool
```

MySQL 8 的帳號預設使用 `caching_sha2_password`。搭配 mysql2 3.26.0 以上時，未使用 TLS 登入這類帳號會以 `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED` 失敗，除非伺服器已快取該密碼。在可信任的網路內，可固定使用前一個版本：

```bash
npm install --save-exact mysql2@3.25.0
```

### 從原始碼建置

```bash
git clone https://github.com/pardnio/node-mysql-pool.git
cd node-mysql-pool
npm install
npm run build
```

建置產物輸出至 `dist/`（CommonJS + `.d.ts`）。

## 設定

`init()` 依下列順序決定讀寫兩端設定，未提供的欄位套用預設值：

| 連線池 | 設定來源（由高到低） |
|--------|----------------------|
| 讀取 | `config.config` → `config.read` → `DB_READ_*` 環境變數 |
| 寫入 | `config.config` → `config.write` → `config.read` → `DB_WRITE_*` 環境變數 |

`database` 為空字串的一端不會建立連線池；對該端發出查詢會拋出 `read connection is not available.`／`write connection is not available.`。

只有 `MySQLConfig` 的七個欄位會傳給 `mysql2`，其他欄位（例如 `ssl`）會被捨棄。

### 環境變數

| 變數 | 必要 | 預設值 | 說明 |
|------|------|--------|------|
| `DB_READ_HOST` | 否 | `localhost` | 讀取端主機 |
| `DB_READ_PORT` | 否 | `3306` | 讀取端連接埠 |
| `DB_READ_USER` | 否 | `root` | 讀取端使用者 |
| `DB_READ_PASSWORD` | 否 | `""` | 讀取端密碼 |
| `DB_READ_DATABASE` | 啟用讀取端時 | `""` | 讀取端資料庫；空值則不建立讀取池 |
| `DB_READ_CHARSET` | 否 | `utf8mb4` | 讀取端字元集 |
| `DB_READ_CONNECTION` | 否 | `4` | 讀取池連線上限 |
| `DB_WRITE_HOST` | 否 | `localhost` | 寫入端主機 |
| `DB_WRITE_PORT` | 否 | `3306` | 寫入端連接埠 |
| `DB_WRITE_USER` | 否 | `root` | 寫入端使用者 |
| `DB_WRITE_PASSWORD` | 否 | `""` | 寫入端密碼 |
| `DB_WRITE_DATABASE` | 啟用寫入端時 | `""` | 寫入端資料庫；空值則不建立寫入池 |
| `DB_WRITE_CHARSET` | 否 | `utf8mb4` | 寫入端字元集 |
| `DB_WRITE_CONNECTION` | 否 | `4` | 寫入池連線上限 |

### 設定物件

```typescript
interface MySQLConfig {
  host?: string;            // 預設 "localhost"
  port?: number;            // 預設 3306
  user?: string;            // 預設 "root"
  password?: string;        // 預設 ""
  database?: string;        // 預設 ""，空值不建立連線池
  charset?: string;         // 預設 "utf8mb4"
  connectionLimit?: number; // 預設 8
}
```

## 使用方式

### 基礎

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

async function main() {
  try {
    // 從 DB_READ_* / DB_WRITE_* 環境變數初始化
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

### 以設定物件初始化

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

// 讀寫分離
await MySQLPool.init({
  read: { host: "replica.local", user: "reader", password: "secret", database: "app" },
  write: { host: "primary.local", user: "writer", password: "secret", database: "app", connectionLimit: 4 },
});
```

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

// 讀寫共用同一組設定
await MySQLPool.init({
  config: { host: "localhost", user: "root", password: "secret", database: "app" },
});
```

### 寫入操作

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

try {
  // INSERT，回傳 insertId（無則為 null）
  const userId = await MySQLPool
    .table("users", "write")
    .insert({ name: "John Doe", email: "john@example.com" });

  // UPDATE，白名單函式（NOW()）原樣嵌入 SQL
  const result = await MySQLPool
    .table("users", "write")
    .where("id", userId)
    .update({ name: "Jane Doe", updated_at: "NOW()" });
  console.log(result.affectedRows);

  // 欄位遞增
  await MySQLPool
    .table("users", "write")
    .where("id", userId)
    .increase("login_count", 1)
    .update();

  // UPSERT：未給 updateData 時，重複鍵以 VALUES() 更新所有欄位
  await MySQLPool
    .table("users", "write")
    .upsert({ email: "john@example.com", name: "John Doe" });

  // UPSERT：指定重複鍵時的更新內容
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

### 進階：JOIN 與分頁總數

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

使用 `total()` 時，原查詢會被包成子查詢 `AS data`，`orderBy()` 套用在外層，因此排序欄位需使用子查詢輸出的欄位名（如 `id`），而非 `orders.id`。排序欄位必須列在 `select()` 中，且選取的欄位名稱不可重複。

### 原生 SQL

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

## API 參考

### 匯出

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";   // 具名匯出
import MySQLPool from "@pardnchiu/mysql-pool";       // 預設匯出
```

套件為 CommonJS。在原生 ES 模組中請用具名匯出；此時預設匯入得到的是整個模組物件，不是類別。

`MySQLPool` 為僅含 static 成員的類別，建構子為 private；查詢建構器狀態存放於 static 欄位，每條鏈必須以 `table()` 開頭以重設狀態。

### 生命週期

| 方法 | 簽章 | 說明 |
|------|------|------|
| `init` | `init(config?: Record<string, MySQLConfig>): Promise<void>` | 建立讀寫連線池並各取一條連線驗證可用；失敗時記錄錯誤並拋出；再次呼叫前先執行 `close()`，既有連線池不會自動關閉 |
| `close` | `close(): Promise<void>` | 關閉並清空讀寫連線池；行程收到 `SIGINT`／`SIGTERM` 時會自動呼叫後 `process.exit(0)` |

### 查詢建構

| 方法 | 簽章 | 說明 |
|------|------|------|
| `table` | `table(tableName: string, target?: "read" \| "write"): typeof MySQLPool` | 重設建構器並指定資料表與 `get()` 使用的連線池，預設 `"read"` |
| `select` | `select(...fields: string[]): typeof MySQLPool` | 指定欄位；含 `.`、`(`、`)` 的欄位不加反引號，可用於 `COUNT(*) AS c` |
| `where` | `where(column: string, operator: any, value?: any): typeof MySQLPool` | 加入 `AND` 條件；兩參數時運算子為 `=`；大寫 `LIKE` 自動前後加 `%`；大寫 `IN` 接受非空陣列 |
| `innerJoin` | `innerJoin(table: string, first: string, operator: string, second?: string): typeof MySQLPool` | `INNER JOIN`；三參數時第三個參數為 `second`，運算子為 `=` |
| `leftJoin` | 同 `innerJoin` | `LEFT JOIN` |
| `rightJoin` | 同 `innerJoin` | `RIGHT JOIN` |
| `orderBy` | `orderBy(column: string, direction?: "ASC" \| "DESC" \| "asc" \| "desc"): typeof MySQLPool` | 加入排序，預設 `ASC`；方向不合法時記錄錯誤並略過 |
| `limit` | `limit(num: number): typeof MySQLPool` | 設定 `LIMIT` |
| `offset` | `offset(num: number): typeof MySQLPool` | 設定 `OFFSET`；須搭配 `limit()` |
| `total` | `total(): typeof MySQLPool` | 結果每列附帶 `total` 欄位（`COUNT(*) OVER()`） |
| `increase` | `increase(target: string, number?: number): typeof MySQLPool` | 為 `update()` 加入 `target = target + number`，預設 `1` |

`where` 的 `operator` 與 `join` 的 `operator` 會直接寫入 SQL，只接受程式內固定值，不可傳入使用者輸入。

### 執行

| 方法 | 簽章 | 說明 |
|------|------|------|
| `get` | `get<T = any>(): Promise<T[]>` | 執行 `SELECT`，使用 `table()` 指定的連線池 |
| `insert` | `insert(data: Record<string, any>): Promise<number \| null>` | 寫入池執行 `INSERT`，回傳 `insertId`，無則 `null` |
| `update` | `update(data?: Record<string, any>): Promise<ResultSetHeader>` | 寫入池執行 `UPDATE`，合併 `data` 與 `increase()` 的 SET 子句；沒有 `where()` 時會更新所有資料列 |
| `upsert` | `upsert(data: Record<string, any>, updateData?: Record<string, any> \| string): Promise<number \| null>` | `INSERT ... ON DUPLICATE KEY UPDATE`；`updateData` 為字串時作為原生 UPDATE 子句，省略時以 `VALUES()` 更新所有欄位 |
| `query` | `query<T = any>(query: string, params?: any[], target?: "read" \| "write"): Promise<T>` | 底層執行器；未指定 `target` 時沿用 `table()` 的設定，超過 20ms 輸出 `[Slow Query: Nms] [SQL]` |
| `read` | `read<T = any>(query: string, params?: any[]): Promise<T>` | 以讀取池執行原生 SQL |
| `write` | `write<T = any>(query: string, params?: any[]): Promise<T>` | 以寫入池執行原生 SQL |

`table()` 未呼叫即執行 `get`／`insert`／`update`／`upsert` 時拋出 `Table not set, ... aborted.`。

### 支援的 MySQL 函式

`update()` 與 `upsert()` 的值（不分大小寫）等於下列任一項時原樣嵌入 SQL，其餘一律綁定參數：

`NOW()`、`CURRENT_TIMESTAMP`、`UUID()`、`RAND()`、`CURDATE()`、`CURTIME()`、`UNIX_TIMESTAMP()`、`UTC_TIMESTAMP()`、`SYSDATE()`、`LOCALTIME()`、`LOCALTIMESTAMP()`、`PI()`、`DATABASE()`、`USER()`、`VERSION()`

`insert()` 不套用白名單，所有值皆綁定參數。

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
