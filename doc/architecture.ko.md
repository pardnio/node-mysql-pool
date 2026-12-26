# node-mysql-pool - 아키텍처

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    App[애플리케이션] --> Init["init()"]
    Init --> Cfg[설정 결정<br/>객체 / 환경 변수]
    Cfg --> RP[(읽기 풀)]
    Cfg --> WP[(쓰기 풀)]
    App --> QB[체이닝 쿼리 빌더]
    App --> Raw["read() / write()"]
    QB --> Exec["query() 실행기<br/>슬로우 쿼리 로그"]
    Raw --> Exec
    Exec --> RP
    Exec --> WP
    Sig[SIGINT / SIGTERM] --> Close["close()"]
    Close --> RP
    Close --> WP
```

## 모듈: 설정 결정

`init()` 메서드는 우선순위에 따라 양쪽 설정을 고르고, `correctConfig()` 함수로 기본값을 채우고, `mysql2` 풀을 만든 뒤 각각 연결을 하나씩 가져와 확인합니다.

```mermaid
graph TB
    subgraph 설정 결정
        Arg["init(config)"] --> RSel{읽기 설정 출처}
        RSel -->|config.config| RC[읽기 설정]
        RSel -->|config.read| RC
        RSel -->|없음| REnv[DB_READ_* 환경 변수] --> RC
        Arg --> WSel{쓰기 설정 출처}
        WSel -->|config.config| WC[쓰기 설정]
        WSel -->|config.write| WC
        WSel -->|config.read| WC
        WSel -->|없음| WEnv[DB_WRITE_* 환경 변수] --> WC
        RC --> Fix1["correctConfig()<br/>기본값 채움"]
        WC --> Fix2["correctConfig()<br/>기본값 채움"]
        Fix1 --> RDb{database 비어 있지 않음}
        Fix2 --> WDb{database 비어 있지 않음}
    end
    RDb -->|예| RP[(읽기 풀)]
    RDb -->|아니요| RNone[읽기 풀 없음]
    WDb -->|예| WP[(쓰기 풀)]
    WDb -->|아니요| WNone[쓰기 풀 없음]
    RP --> Ping1[연결을 가져와 반납]
    WP --> Ping2[연결을 가져와 반납]
```

## 모듈: 쿼리 빌더

빌더 상태는 모두 `MySQLPool` 클래스의 static 필드에 있습니다. `table()` 호출이 상태를 초기화하고, 다른 메서드가 조각을 추가하며, `get()`/`insert()`/`update()`/`upsert()` 메서드가 SQL을 조립해 실행기에 넘깁니다.

```mermaid
graph TB
    subgraph 쿼리 빌더
        Table["table(name, target)"] --> Reset["reset()<br/>상태 초기화"]
        Reset --> State[(static 빌더 상태<br/>tableName / selectAry / joinAry<br/>whereAry / bindingAry / orderAry<br/>setAry / limit / offset / withTotal)]
        Select["select()"] --> State
        Join["innerJoin / leftJoin / rightJoin"] --> State
        Where["where()<br/>LIKE는 % 추가 / IN은 배열"] --> State
        Order["orderBy()"] --> State
        Page["limit() / offset()"] --> State
        Total["total()"] --> State
        Inc["increase()"] --> State
        State --> Get["get()<br/>SELECT"]
        State --> Ins["insert()<br/>INSERT"]
        State --> Upd["update()<br/>UPDATE"]
        State --> Ups["upsert()<br/>ON DUPLICATE KEY UPDATE"]
        WL[MySQL 함수 허용 목록] --> Upd
        WL --> Ups
    end
    Get --> Exec["query()"]
    Ins --> Exec
    Upd --> Exec
    Ups --> Exec
```

### `get()` 조립 순서

```mermaid
graph LR
    S[SELECT fields FROM table] --> J[JOIN clauses]
    J --> W[WHERE ... AND ...]
    W --> T{"total()?"}
    T -->|예| Wrap["SELECT COUNT(*) OVER() AS total, data.*<br/>FROM (...) AS data"]
    T -->|아니요| O
    Wrap --> O[ORDER BY]
    O --> L[LIMIT]
    L --> Off[OFFSET]
```

## 모듈: 실행기

`query()` 메서드는 데이터베이스와 통신하는 유일한 곳입니다. 대상에 따라 풀을 고르고, 쿼리 시간을 재고, `finally` 블록에서 연결을 반납합니다. `read()`/`write()` 메서드는 대상이 정해진 원시 SQL 진입점입니다.

```mermaid
graph TB
    subgraph 실행기
        Q["query(sql, params, target)"] --> Tgt{"target<br/>생략 시 table()"}
        Tgt -->|read| RP[(읽기 풀)]
        Tgt -->|write| WP[(쓰기 풀)]
        RP --> Chk{풀 존재}
        WP --> Chk
        Chk -->|아니요| Err[connection is not available 오류 발생]
        Chk -->|예| Conn[getConnection]
        Conn --> Run["connection.query(sql, params)"]
        Run --> Dur{duration > 20ms}
        Dur -->|예| Log[슬로우 쿼리 기록]
        Dur -->|아니요| Ret[결과 반환]
        Log --> Ret
        Run --> Rel[finally에서 연결 반납]
    end
    Read["read()"] -->|읽기 고정| Q
    Write["write()"] -->|쓰기 고정| Q
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant App as 애플리케이션
    participant QB as 쿼리 빌더
    participant Exec as query()
    participant Pool as 풀
    participant DB as MySQL

    App->>QB: table("users").where("status", "active")
    QB->>QB: reset() 후 WHERE와 바인딩 추가
    App->>QB: get()
    QB->>QB: SELECT SQL 조립
    QB->>Exec: query(sql, bindings)
    Exec->>Pool: getConnection()
    Pool-->>Exec: PoolConnection
    Exec->>DB: query(sql, bindings)
    DB-->>Exec: rows
    Exec->>Exec: 20ms 초과 시 슬로우 쿼리 기록
    Exec->>Pool: release()
    Exec-->>App: rows
```

## 상태 머신

```mermaid
stateDiagram-v2
    [*] --> 초기화전
    초기화전 --> 준비됨: init() 성공
    초기화전 --> 초기화전: init() 실패 및 예외
    준비됨 --> 준비됨: 쿼리
    준비됨 --> 닫힘: close()
    준비됨 --> 닫힘: SIGINT / SIGTERM
    닫힘 --> 준비됨: init()
    닫힘 --> [*]
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
