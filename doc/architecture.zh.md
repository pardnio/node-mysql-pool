# node-mysql-pool - 架構

最後更新：2026-10-07

> 返回 [README](./README.zh.md)

## 概覽

```mermaid
graph TB
    App[應用程式] --> Init["init()"]
    Init --> Cfg[設定解析<br/>設定物件 / 環境變數]
    Cfg --> RP[(讀取連線池)]
    Cfg --> WP[(寫入連線池)]
    App --> QB[鏈式查詢建構器]
    App --> Raw["read() / write()"]
    QB --> Exec["query() 執行器<br/>慢查詢記錄"]
    Raw --> Exec
    Exec --> RP
    Exec --> WP
    Sig[SIGINT / SIGTERM] --> Close["close()"]
    Close --> RP
    Close --> WP
```

## Module: 設定解析

`init()` 依優先順序挑選讀寫兩端設定，經 `correctConfig()` 補齊預設值後建立 `mysql2` 連線池，並各取一條連線驗證可用。

```mermaid
graph TB
    subgraph 設定解析
        Arg["init(config)"] --> RSel{讀取端來源}
        RSel -->|config.config| RC[讀取設定]
        RSel -->|config.read| RC
        RSel -->|皆無| REnv[DB_READ_* 環境變數] --> RC
        Arg --> WSel{寫入端來源}
        WSel -->|config.config| WC[寫入設定]
        WSel -->|config.write| WC
        WSel -->|config.read| WC
        WSel -->|皆無| WEnv[DB_WRITE_* 環境變數] --> WC
        RC --> Fix1["correctConfig()<br/>補齊預設值"]
        WC --> Fix2["correctConfig()<br/>補齊預設值"]
        Fix1 --> RDb{database 非空}
        Fix2 --> WDb{database 非空}
    end
    RDb -->|是| RP[(讀取連線池)]
    RDb -->|否| RNone[不建立讀取池]
    WDb -->|是| WP[(寫入連線池)]
    WDb -->|否| WNone[不建立寫入池]
    RP --> Ping1[取得連線並釋放]
    WP --> Ping2[取得連線並釋放]
```

## Module: 查詢建構器

所有建構狀態存放於 `MySQLPool` 的 static 欄位；`table()` 重設狀態，其餘方法累加片段，`get()`／`insert()`／`update()`／`upsert()` 組出 SQL 交給執行器。

```mermaid
graph TB
    subgraph 查詢建構器
        Table["table(name, target)"] --> Reset["reset()<br/>清空狀態"]
        Reset --> State[(static 建構狀態<br/>tableName / selectAry / joinAry<br/>whereAry / bindingAry / orderAry<br/>setAry / limit / offset / withTotal)]
        Select["select()"] --> State
        Join["innerJoin / leftJoin / rightJoin"] --> State
        Where["where()<br/>LIKE 加 % / IN 陣列"] --> State
        Order["orderBy()"] --> State
        Page["limit() / offset()"] --> State
        Total["total()"] --> State
        Inc["increase()"] --> State
        State --> Get["get()<br/>SELECT"]
        State --> Ins["insert()<br/>INSERT"]
        State --> Upd["update()<br/>UPDATE"]
        State --> Ups["upsert()<br/>ON DUPLICATE KEY UPDATE"]
        WL[MySQL 函式白名單] --> Upd
        WL --> Ups
    end
    Get --> Exec["query()"]
    Ins --> Exec
    Upd --> Exec
    Ups --> Exec
```

### `get()` 組合順序

```mermaid
graph LR
    S[SELECT 欄位 FROM 資料表] --> J[JOIN 子句]
    J --> W[WHERE ... AND ...]
    W --> T{"total()?"}
    T -->|是| Wrap["SELECT COUNT(*) OVER() AS total, data.*<br/>FROM (...) AS data"]
    T -->|否| O
    Wrap --> O[ORDER BY]
    O --> L[LIMIT]
    L --> Off[OFFSET]
```

## Module: 執行器

`query()` 為唯一實際與資料庫互動的位置，依目標選擇連線池、計時並在 `finally` 釋放連線；`read()`／`write()` 為固定目標的原生 SQL 入口。

```mermaid
graph TB
    subgraph 執行器
        Q["query(sql, params, target)"] --> Tgt{"target<br/>未指定則沿用 table()"}
        Tgt -->|read| RP[(讀取連線池)]
        Tgt -->|write| WP[(寫入連線池)]
        RP --> Chk{連線池存在}
        WP --> Chk
        Chk -->|否| Err[拋出 connection is not available]
        Chk -->|是| Conn[getConnection]
        Conn --> Run["connection.query(sql, params)"]
        Run --> Dur{耗時 > 20ms}
        Dur -->|是| Log[輸出 Slow Query 記錄]
        Dur -->|否| Ret[回傳結果]
        Log --> Ret
        Run --> Rel[finally 釋放連線]
    end
    Read["read()"] -->|固定 read| Q
    Write["write()"] -->|固定 write| Q
```

## 資料流

```mermaid
sequenceDiagram
    participant App as 應用程式
    participant QB as 查詢建構器
    participant Exec as query()
    participant Pool as 連線池
    participant DB as MySQL

    App->>QB: table("users").where("status", "active")
    QB->>QB: reset() 並累加 WHERE 與綁定值
    App->>QB: get()
    QB->>QB: 組合 SELECT SQL
    QB->>Exec: query(sql, bindings)
    Exec->>Pool: getConnection()
    Pool-->>Exec: PoolConnection
    Exec->>DB: query(sql, bindings)
    DB-->>Exec: rows
    Exec->>Exec: 耗時 > 20ms 時輸出慢查詢記錄
    Exec->>Pool: release()
    Exec-->>App: rows
```

## 狀態機

```mermaid
stateDiagram-v2
    [*] --> 未初始化
    未初始化 --> 就緒: init() 成功
    未初始化 --> 未初始化: init() 失敗並拋出
    就緒 --> 就緒: 查詢
    就緒 --> 已關閉: close()
    就緒 --> 已關閉: SIGINT / SIGTERM
    已關閉 --> 就緒: init()
    已關閉 --> [*]
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
