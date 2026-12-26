# node-mysql-pool - アーキテクチャ

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 全体像

```mermaid
graph TB
    App[アプリケーション] --> Init["init()"]
    Init --> Cfg[設定の解決<br/>オブジェクト / 環境変数]
    Cfg --> RP[(読み取りプール)]
    Cfg --> WP[(書き込みプール)]
    App --> QB[チェーン式クエリビルダー]
    App --> Raw["read() / write()"]
    QB --> Exec["query() 実行<br/>スロークエリログ"]
    Raw --> Exec
    Exec --> RP
    Exec --> WP
    Sig[SIGINT / SIGTERM] --> Close["close()"]
    Close --> RP
    Close --> WP
```

## モジュール：設定の解決

`init()` は優先順位に従って両側の設定を選び、`correctConfig()` で既定値を補い、`mysql2` プールを作成し、それぞれから接続を 1 本取得して確認します。

```mermaid
graph TB
    subgraph 設定の解決
        Arg["init(config)"] --> RSel{読み取りの設定元}
        RSel -->|config.config| RC[読み取り設定]
        RSel -->|config.read| RC
        RSel -->|なし| REnv[DB_READ_* 環境変数] --> RC
        Arg --> WSel{書き込みの設定元}
        WSel -->|config.config| WC[書き込み設定]
        WSel -->|config.write| WC
        WSel -->|config.read| WC
        WSel -->|なし| WEnv[DB_WRITE_* 環境変数] --> WC
        RC --> Fix1["correctConfig()<br/>既定値を補う"]
        WC --> Fix2["correctConfig()<br/>既定値を補う"]
        Fix1 --> RDb{database が空でない}
        Fix2 --> WDb{database が空でない}
    end
    RDb -->|はい| RP[(読み取りプール)]
    RDb -->|いいえ| RNone[読み取りプールなし]
    WDb -->|はい| WP[(書き込みプール)]
    WDb -->|いいえ| WNone[書き込みプールなし]
    RP --> Ping1[接続を取得して返却]
    WP --> Ping2[接続を取得して返却]
```

## モジュール：クエリビルダー

ビルダーの状態はすべて `MySQLPool` の static フィールドにあります。`table()` が状態をリセットし、他のメソッドが断片を追加し、`get()`/`insert()`/`update()`/`upsert()` が SQL を組み立てて実行メソッドに渡します。

```mermaid
graph TB
    subgraph クエリビルダー
        Table["table(name, target)"] --> Reset["reset()<br/>状態を消去"]
        Reset --> State[(static のビルダー状態<br/>tableName / selectAry / joinAry<br/>whereAry / bindingAry / orderAry<br/>setAry / limit / offset / withTotal)]
        Select["select()"] --> State
        Join["innerJoin / leftJoin / rightJoin"] --> State
        Where["where()<br/>LIKE は % を付加 / IN は配列"] --> State
        Order["orderBy()"] --> State
        Page["limit() / offset()"] --> State
        Total["total()"] --> State
        Inc["increase()"] --> State
        State --> Get["get()<br/>SELECT"]
        State --> Ins["insert()<br/>INSERT"]
        State --> Upd["update()<br/>UPDATE"]
        State --> Ups["upsert()<br/>ON DUPLICATE KEY UPDATE"]
        WL[MySQL 関数の許可リスト] --> Upd
        WL --> Ups
    end
    Get --> Exec["query()"]
    Ins --> Exec
    Upd --> Exec
    Ups --> Exec
```

### `get()` の組み立て順

```mermaid
graph LR
    S[SELECT fields FROM table] --> J[JOIN clauses]
    J --> W[WHERE ... AND ...]
    W --> T{"total()?"}
    T -->|はい| Wrap["SELECT COUNT(*) OVER() AS total, data.*<br/>FROM (...) AS data"]
    T -->|いいえ| O
    Wrap --> O[ORDER BY]
    O --> L[LIMIT]
    L --> Off[OFFSET]
```

## モジュール：実行

`query()` はデータベースとやり取りする唯一の場所です。対象に応じてプールを選び、クエリの時間を計測し、`finally` で接続を返却します。`read()`/`write()` は対象が決まっている生 SQL の入口です。

```mermaid
graph TB
    subgraph 実行
        Q["query(sql, params, target)"] --> Tgt{"target<br/>省略時は table()"}
        Tgt -->|read| RP[(読み取りプール)]
        Tgt -->|write| WP[(書き込みプール)]
        RP --> Chk{プールがある}
        WP --> Chk
        Chk -->|いいえ| Err[connection is not available を投げる]
        Chk -->|はい| Conn[getConnection]
        Conn --> Run["connection.query(sql, params)"]
        Run --> Dur{duration > 20ms}
        Dur -->|はい| Log[スロークエリを記録]
        Dur -->|いいえ| Ret[結果を返す]
        Log --> Ret
        Run --> Rel[finally で接続を返却]
    end
    Read["read()"] -->|読み取り固定| Q
    Write["write()"] -->|書き込み固定| Q
```

## データの流れ

```mermaid
sequenceDiagram
    participant App as アプリケーション
    participant QB as クエリビルダー
    participant Exec as query()
    participant Pool as プール
    participant DB as MySQL

    App->>QB: table("users").where("status", "active")
    QB->>QB: reset() 後に WHERE とバインド値を追加
    App->>QB: get()
    QB->>QB: SELECT 文を組み立て
    QB->>Exec: query(sql, bindings)
    Exec->>Pool: getConnection()
    Pool-->>Exec: PoolConnection
    Exec->>DB: query(sql, bindings)
    DB-->>Exec: rows
    Exec->>Exec: 20ms を超えたらスロークエリを記録
    Exec->>Pool: release()
    Exec-->>App: rows
```

## 状態遷移

```mermaid
stateDiagram-v2
    [*] --> 未初期化
    未初期化 --> 準備完了: init() 成功
    未初期化 --> 未初期化: init() が失敗して例外
    準備完了 --> 準備完了: クエリ
    準備完了 --> 終了: close()
    準備完了 --> 終了: SIGINT / SIGTERM
    終了 --> 準備完了: init()
    終了 --> [*]
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
