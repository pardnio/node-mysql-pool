# node-mysql-pool - Architecture

Last updated: 2026-10-07

> Back to [README](../README.md)

## Overview

```mermaid
graph TB
    App[Application] --> Init["init()"]
    Init --> Cfg[Config Resolution<br/>object / env vars]
    Cfg --> RP[(Read Pool)]
    Cfg --> WP[(Write Pool)]
    App --> QB[Chainable Query Builder]
    App --> Raw["read() / write()"]
    QB --> Exec["query() Executor<br/>slow query log"]
    Raw --> Exec
    Exec --> RP
    Exec --> WP
    Sig[SIGINT / SIGTERM] --> Close["close()"]
    Close --> RP
    Close --> WP
```

## Module: Config Resolution

`init()` picks each side's config by priority, fills defaults through `correctConfig()`, creates the `mysql2` pools, and checks out one connection from each to verify it.

```mermaid
graph TB
    subgraph Config Resolution
        Arg["init(config)"] --> RSel{Read source}
        RSel -->|config.config| RC[Read config]
        RSel -->|config.read| RC
        RSel -->|none| REnv[DB_READ_* env vars] --> RC
        Arg --> WSel{Write source}
        WSel -->|config.config| WC[Write config]
        WSel -->|config.write| WC
        WSel -->|config.read| WC
        WSel -->|none| WEnv[DB_WRITE_* env vars] --> WC
        RC --> Fix1["correctConfig()<br/>fill defaults"]
        WC --> Fix2["correctConfig()<br/>fill defaults"]
        Fix1 --> RDb{database non-empty}
        Fix2 --> WDb{database non-empty}
    end
    RDb -->|yes| RP[(Read Pool)]
    RDb -->|no| RNone[No read pool]
    WDb -->|yes| WP[(Write Pool)]
    WDb -->|no| WNone[No write pool]
    RP --> Ping1[Get and release a connection]
    WP --> Ping2[Get and release a connection]
```

## Module: Query Builder

All builder state lives in static fields on `MySQLPool`. `table()` resets it, the other methods append fragments, and `get()`/`insert()`/`update()`/`upsert()` assemble the SQL and hand it to the executor.

```mermaid
graph TB
    subgraph Query Builder
        Table["table(name, target)"] --> Reset["reset()<br/>clear state"]
        Reset --> State[(static builder state<br/>tableName / selectAry / joinAry<br/>whereAry / bindingAry / orderAry<br/>setAry / limit / offset / withTotal)]
        Select["select()"] --> State
        Join["innerJoin / leftJoin / rightJoin"] --> State
        Where["where()<br/>LIKE adds % / IN array"] --> State
        Order["orderBy()"] --> State
        Page["limit() / offset()"] --> State
        Total["total()"] --> State
        Inc["increase()"] --> State
        State --> Get["get()<br/>SELECT"]
        State --> Ins["insert()<br/>INSERT"]
        State --> Upd["update()<br/>UPDATE"]
        State --> Ups["upsert()<br/>ON DUPLICATE KEY UPDATE"]
        WL[MySQL function allowlist] --> Upd
        WL --> Ups
    end
    Get --> Exec["query()"]
    Ins --> Exec
    Upd --> Exec
    Ups --> Exec
```

### `get()` Assembly Order

```mermaid
graph LR
    S[SELECT fields FROM table] --> J[JOIN clauses]
    J --> W[WHERE ... AND ...]
    W --> T{"total()?"}
    T -->|yes| Wrap["SELECT COUNT(*) OVER() AS total, data.*<br/>FROM (...) AS data"]
    T -->|no| O
    Wrap --> O[ORDER BY]
    O --> L[LIMIT]
    L --> Off[OFFSET]
```

## Module: Executor

`query()` is the only place that talks to the database: it selects the pool by target, times the query, and releases the connection in `finally`. `read()`/`write()` are raw SQL entry points with a fixed target.

```mermaid
graph TB
    subgraph Executor
        Q["query(sql, params, target)"] --> Tgt{"target<br/>falls back to table()"}
        Tgt -->|read| RP[(Read Pool)]
        Tgt -->|write| WP[(Write Pool)]
        RP --> Chk{pool exists}
        WP --> Chk
        Chk -->|no| Err[throw connection is not available]
        Chk -->|yes| Conn[getConnection]
        Conn --> Run["connection.query(sql, params)"]
        Run --> Dur{duration > 20ms}
        Dur -->|yes| Log[Log Slow Query]
        Dur -->|no| Ret[Return results]
        Log --> Ret
        Run --> Rel[finally release connection]
    end
    Read["read()"] -->|fixed read| Q
    Write["write()"] -->|fixed write| Q
```

## Data Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant QB as Query Builder
    participant Exec as query()
    participant Pool as Pool
    participant DB as MySQL

    App->>QB: table("users").where("status", "active")
    QB->>QB: reset() and append WHERE and bindings
    App->>QB: get()
    QB->>QB: Assemble SELECT SQL
    QB->>Exec: query(sql, bindings)
    Exec->>Pool: getConnection()
    Pool-->>Exec: PoolConnection
    Exec->>DB: query(sql, bindings)
    DB-->>Exec: rows
    Exec->>Exec: Log slow query if > 20ms
    Exec->>Pool: release()
    Exec-->>App: rows
```

## State Machine

```mermaid
stateDiagram-v2
    [*] --> Uninitialized
    Uninitialized --> Ready: init() succeeds
    Uninitialized --> Uninitialized: init() fails and throws
    Ready --> Ready: query
    Ready --> Closed: close()
    Ready --> Closed: SIGINT / SIGTERM
    Closed --> Ready: init()
    Closed --> [*]
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
