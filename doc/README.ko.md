최종 업데이트: 2026-12-26

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

> [!WARNING]
> **2026-10-30에 보관 처리되었습니다.** node-mysql-pool은 더 이상 유지보수되지 않으며 최종 릴리스는 `0.1.5`입니다. `npm install @pardnchiu/mysql-pool` 명령은 계속 사용할 수 있지만 새 기능, 버그 수정, 보안 업데이트는 배포되지 않고 issue와 pull request도 더 이상 받지 않습니다.

***

<p align="center">
<strong>CHAIN YOUR MYSQL QUERIES ACROSS READ AND WRITE POOLS!</strong>
</p>

<p align="center">
<a href="https://www.npmjs.com/package/@pardnchiu/mysql-pool"><img src="https://img.shields.io/npm/v/@pardnchiu/mysql-pool?include_prereleases&style=for-the-badge" alt="npm"></a>
<a href="https://www.jsdelivr.com/package/npm/@pardnchiu/mysql-pool"><img src="https://img.shields.io/jsdelivr/npm/hm/@pardnchiu/mysql-pool?include_prereleases&style=for-the-badge" alt="Downloads"></a>
<a href="https://www.npmjs.com/package/@pardnchiu/mysql-pool"><img src="https://img.shields.io/npm/l/@pardnchiu/mysql-pool?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://node-mysql-pool.pardn.io/ko/">문서</a>
</p>

***

> 읽기/쓰기 분리, 체이닝 쿼리 빌더, 슬로우 쿼리 기록을 갖춘 Node.js용 MySQL 커넥션 풀

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `npm install @pardnchiu/mysql-pool` · [전체 문서](./doc.ko.md)

- **읽기/쓰기 분리 풀** — 읽기 풀과 쓰기 풀을 따로 두고 설정 객체나 `DB_READ_*`/`DB_WRITE_*` 환경 변수로 설정합니다. 설정 객체에서 쓰기 쪽을 생략하면 읽기 쪽 설정을 사용합니다.
- **체이닝 쿼리 빌더** — `table()`부터 `get()`까지 select, where, join, orderBy, limit를 이어 쓸 수 있으며, 값은 문자열 연결이 아니라 모두 플레이스홀더로 바인딩합니다.
- **쿼리 한 번으로 전체 건수까지** — `total()`은 `COUNT(*) OVER()` 윈도 함수로 전체 건수를 함께 반환하므로 페이지네이션을 위해 COUNT 쿼리를 따로 실행할 필요가 없습니다.
- **MySQL 함수 허용 목록을 갖춘 UPSERT** — `NOW()`, `UUID()` 등 허용 목록 함수와 일치하는 값은 그대로 SQL에 들어가고, 그 외에는 모두 매개변수로 바인딩합니다.
- **슬로우 쿼리 기록과 안전한 종료** — 20ms를 넘긴 쿼리의 걸린 시간과 SQL을 기록하고, `SIGINT`/`SIGTERM`을 받으면 두 풀을 자동으로 해제합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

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
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)로 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnio/node-mysql-pool/issues/new) to share an idea.

<a href="https://github.com/pardnio/node-mysql-pool/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/node-mysql-pool&cache_bust=2026-12-26" alt="node-mysql-pool contributors" />
</a>

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
