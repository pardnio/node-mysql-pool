# node-mysql-pool - 문서

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- Node.js 20 이상
- MySQL 8.0 이상(`total()` 메서드는 `COUNT(*) OVER()` 윈도 함수를 사용합니다. `total()` 메서드를 쓰지 않으면 5.7에서도 동작합니다)
- `mysql2` ^3.14.1(dependency와 peerDependency에 모두 기재)

## 설치

### npm 사용

```bash
npm install @pardnchiu/mysql-pool
```

MySQL 8 계정은 기본적으로 `caching_sha2_password` 방식을 사용합니다. mysql2 3.26.0 이상에서 TLS 없이 이 계정으로 로그인하면, 서버에 비밀번호가 이미 캐시된 경우를 제외하고 `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED` 오류로 실패합니다. 신뢰할 수 있는 네트워크에서는 바로 이전 릴리스로 고정할 수 있습니다.

```bash
npm install --save-exact mysql2@3.25.0
```

### 소스에서 빌드

```bash
git clone https://github.com/pardnio/node-mysql-pool.git
cd node-mysql-pool
npm install
npm run build
```

빌드하면 CommonJS와 `.d.ts` 파일이 `dist/` 폴더에 출력됩니다.

## 설정

`init()` 메서드는 아래 순서로 양쪽 설정을 정하고, 빠진 항목에는 기본값을 사용합니다.

| 풀 | 설정 출처(우선순위가 높은 순) |
|------|-------------------------------|
| 읽기 | `config.config` → `config.read` → `DB_READ_*` 환경 변수 |
| 쓰기 | `config.config` → `config.write` → `config.read` → `DB_WRITE_*` 환경 변수 |

`database` 값이 비어 있는 쪽은 풀이 만들어지지 않으며, 그쪽으로 쿼리하면 `read connection is not available.` / `write connection is not available.` 오류를 던집니다.

`mysql2` 패키지에는 `MySQLConfig`의 일곱 항목만 전달되며 `ssl` 등의 다른 항목은 버려집니다.

### 환경 변수

| 변수 | 필수 | 기본값 | 설명 |
|----------|----------|---------|-------------|
| `DB_READ_HOST` | 아니요 | `localhost` | 읽기 쪽 호스트 |
| `DB_READ_PORT` | 아니요 | `3306` | 읽기 쪽 포트 |
| `DB_READ_USER` | 아니요 | `root` | 읽기 쪽 사용자 |
| `DB_READ_PASSWORD` | 아니요 | `""` | 읽기 쪽 비밀번호 |
| `DB_READ_DATABASE` | 읽기 풀을 쓸 때 | `""` | 읽기 쪽 데이터베이스. 비어 있으면 읽기 풀을 만들지 않습니다 |
| `DB_READ_CHARSET` | 아니요 | `utf8mb4` | 읽기 쪽 문자 집합 |
| `DB_READ_CONNECTION` | 아니요 | `4` | 읽기 풀의 연결 수 상한 |
| `DB_WRITE_HOST` | 아니요 | `localhost` | 쓰기 쪽 호스트 |
| `DB_WRITE_PORT` | 아니요 | `3306` | 쓰기 쪽 포트 |
| `DB_WRITE_USER` | 아니요 | `root` | 쓰기 쪽 사용자 |
| `DB_WRITE_PASSWORD` | 아니요 | `""` | 쓰기 쪽 비밀번호 |
| `DB_WRITE_DATABASE` | 쓰기 풀을 쓸 때 | `""` | 쓰기 쪽 데이터베이스. 비어 있으면 쓰기 풀을 만들지 않습니다 |
| `DB_WRITE_CHARSET` | 아니요 | `utf8mb4` | 쓰기 쪽 문자 집합 |
| `DB_WRITE_CONNECTION` | 아니요 | `4` | 쓰기 풀의 연결 수 상한 |

### 설정 객체

```typescript
interface MySQLConfig {
  host?: string;            // 기본값 "localhost"
  port?: number;            // 기본값 3306
  user?: string;            // 기본값 "root"
  password?: string;        // 기본값 ""
  database?: string;        // 기본값 "", 비어 있으면 풀을 만들지 않음
  charset?: string;         // 기본값 "utf8mb4"
  connectionLimit?: number; // 기본값 8
}
```

## 사용법

### 기본

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

async function main() {
  try {
    // DB_READ_* / DB_WRITE_* 환경 변수로 초기화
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

### 설정 객체로 초기화

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

// 읽기/쓰기 분리
await MySQLPool.init({
  read: { host: "replica.local", user: "reader", password: "secret", database: "app" },
  write: { host: "primary.local", user: "writer", password: "secret", database: "app", connectionLimit: 4 },
});
```

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

// 두 풀이 같은 설정을 사용
await MySQLPool.init({
  config: { host: "localhost", user: "root", password: "secret", database: "app" },
});
```

### 쓰기 작업

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";

try {
  // INSERT는 insertId(없으면 null)를 반환
  const userId = await MySQLPool
    .table("users", "write")
    .insert({ name: "John Doe", email: "john@example.com" });

  // UPDATE에서는 NOW() 등 허용 목록 함수가 그대로 SQL에 들어감
  const result = await MySQLPool
    .table("users", "write")
    .where("id", userId)
    .update({ name: "Jane Doe", updated_at: "NOW()" });
  console.log(result.affectedRows);

  // 열 값 증가
  await MySQLPool
    .table("users", "write")
    .where("id", userId)
    .increase("login_count", 1)
    .update();

  // UPSERT: updateData를 생략하면 VALUES()로 모든 열을 수정
  await MySQLPool
    .table("users", "write")
    .upsert({ email: "john@example.com", name: "John Doe" });

  // UPSERT: 키 중복 시 수정할 내용을 지정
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

### 고급: 조인과 페이지네이션 전체 건수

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

`total()` 메서드를 쓰면 쿼리가 서브쿼리 `AS data` 형태로 감싸지고 `orderBy()` 정렬은 바깥 쿼리에 적용됩니다. 따라서 `orders.id` 대신 서브쿼리가 출력하는 열 이름(예: `id`)으로 정렬하세요. 정렬할 열은 `select()` 목록에 있어야 하며, 선택한 열의 이름은 서로 달라야 합니다.

### 원시 SQL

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

## API 레퍼런스

### 내보내기

```typescript
import { MySQLPool } from "@pardnchiu/mysql-pool";   // 이름 있는 내보내기
import MySQLPool from "@pardnchiu/mysql-pool";       // 기본 내보내기
```

패키지는 CommonJS입니다. 네이티브 ES 모듈에서는 이름 있는 내보내기를 사용하세요. 이때 기본 가져오기로 얻는 것은 클래스가 아니라 모듈 객체 전체입니다.

`MySQLPool` 클래스에는 static 멤버와 private 생성자만 있습니다. 빌더 상태가 static 필드에 있으므로, 상태를 초기화하는 `table()` 호출로 모든 체인을 시작해야 합니다.

### 수명 주기

| 메서드 | 시그니처 | 설명 |
|--------|-----------|-------------|
| `init` | `init(config?: Record<string, MySQLConfig>): Promise<void>` | 읽기 풀과 쓰기 풀을 만들고 각각 연결을 하나씩 가져와 확인합니다. 실패하면 기록한 뒤 다시 던집니다. 기존 풀은 닫히지 않으므로 다시 호출하기 전에 `close()` 메서드를 실행하세요 |
| `close` | `close(): Promise<void>` | 두 풀을 닫고 참조를 지웁니다. `SIGINT`/`SIGTERM` 시그널을 받으면 `process.exit(0)` 호출 전에 자동으로 실행됩니다 |

### 쿼리 조립

| 메서드 | 시그니처 | 설명 |
|--------|-----------|-------------|
| `table` | `table(tableName: string, target?: "read" \| "write"): typeof MySQLPool` | 빌더를 초기화하고 테이블과 `get()` 메서드가 쓸 풀을 정합니다. 기본값 `"read"` |
| `select` | `select(...fields: string[]): typeof MySQLPool` | 열을 지정합니다. `.`, `(`, `)` 문자가 있는 열 이름은 백틱으로 감싸지 않으므로 `COUNT(*) AS c` 형태도 쓸 수 있습니다 |
| `where` | `where(column: string, operator: any, value?: any): typeof MySQLPool` | `AND` 조건을 추가합니다. 인수가 2개이면 `=` 비교이며, 대문자 `LIKE`는 값 앞뒤에 `%` 문자를 붙이고, 대문자 `IN`는 비어 있지 않은 배열을 받습니다 |
| `innerJoin` | `innerJoin(table: string, first: string, operator: string, second?: string): typeof MySQLPool` | `INNER JOIN`. 인수가 3개이면 세 번째 값이 `second` 인수가 되고 연산자는 `=`입니다 |
| `leftJoin` | `innerJoin`와 같음 | `LEFT JOIN` |
| `rightJoin` | `innerJoin`와 같음 | `RIGHT JOIN` |
| `orderBy` | `orderBy(column: string, direction?: "ASC" \| "DESC" \| "asc" \| "desc"): typeof MySQLPool` | 정렬을 추가합니다. 기본값 `ASC`. 잘못된 방향은 기록하고 건너뜁니다 |
| `limit` | `limit(num: number): typeof MySQLPool` | `LIMIT` 값을 지정합니다 |
| `offset` | `offset(num: number): typeof MySQLPool` | `OFFSET` 값을 지정합니다. `limit()` 필요 |
| `total` | `total(): typeof MySQLPool` | 모든 행에 `total` 열을 추가합니다(`COUNT(*) OVER()`) |
| `increase` | `increase(target: string, number?: number): typeof MySQLPool` | `update()`에 `target = target + number` 식을 추가합니다. 기본값 `1` |

`where` 및 조인 메서드의 `operator` 값은 SQL에 그대로 기록됩니다. 코드에 있는 고정 값만 전달하고 사용자 입력은 전달하지 마세요.

### 실행

| 메서드 | 시그니처 | 설명 |
|--------|-----------|-------------|
| `get` | `get<T = any>(): Promise<T[]>` | `table()` 호출에서 고른 풀에서 `SELECT` 문을 실행합니다 |
| `insert` | `insert(data: Record<string, any>): Promise<number \| null>` | 쓰기 풀에서 `INSERT` 문을 실행하고 `insertId` 또는 `null` 값을 반환합니다 |
| `update` | `update(data?: Record<string, any>): Promise<ResultSetHeader>` | 쓰기 풀에서 `UPDATE` 문을 실행하며 `data` 값과 `increase()` 메서드의 SET 절을 합칩니다. `where()` 없이 호출하면 모든 행을 수정합니다 |
| `upsert` | `upsert(data: Record<string, any>, updateData?: Record<string, any> \| string): Promise<number \| null>` | `INSERT ... ON DUPLICATE KEY UPDATE`. `updateData` 값이 문자열이면 그대로 UPDATE 절로 쓰고, 생략하면 `VALUES()` 함수로 모든 열을 수정합니다 |
| `query` | `query<T = any>(query: string, params?: any[], target?: "read" \| "write"): Promise<T>` | 기반 실행 메서드입니다. `target` 값을 생략하면 `table()` 호출에서 지정한 풀을 쓰고, 20ms를 넘으면 `[Slow Query: Nms] [SQL]` 형식으로 기록합니다 |
| `read` | `read<T = any>(query: string, params?: any[]): Promise<T>` | 읽기 풀에서 원시 SQL을 실행합니다 |
| `write` | `write<T = any>(query: string, params?: any[]): Promise<T>` | 쓰기 풀에서 원시 SQL을 실행합니다 |

`table()` 호출 없이 `get`/`insert`/`update`/`upsert` 메서드를 호출하면 `Table not set, ... aborted.` 오류를 던집니다.

### 지원하는 MySQL 함수

`update()`와 `upsert()` 메서드에서는 값이 다음 중 하나와 같으면(대소문자 구분 없음) SQL에 그대로 기록되고, 그 외의 값은 모두 매개변수로 바인딩됩니다.

`NOW()`, `CURRENT_TIMESTAMP`, `UUID()`, `RAND()`, `CURDATE()`, `CURTIME()`, `UNIX_TIMESTAMP()`, `UTC_TIMESTAMP()`, `SYSDATE()`, `LOCALTIME()`, `LOCALTIMESTAMP()`, `PI()`, `DATABASE()`, `USER()`, `VERSION()`

`insert()` 메서드에는 허용 목록이 적용되지 않으며 모든 값이 매개변수로 바인딩됩니다.

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
