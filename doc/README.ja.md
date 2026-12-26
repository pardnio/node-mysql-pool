最終更新：2026-12-26

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

> [!WARNING]
> **2026-10-30 にアーカイブしました。** node-mysql-pool の保守は終了しています。最終リリースは `0.1.5` です。`npm install @pardnchiu/mysql-pool` は引き続き利用できますが、新機能、バグ修正、セキュリティ更新は公開されず、issue と pull request も受け付けません。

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
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://node-mysql-pool.pardn.io/ja/">ドキュメント</a>
</p>

***

> 読み書きの分離、チェーン式クエリビルダー、スロークエリの記録を備えた Node.js 向け MySQL コネクションプール

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `npm install @pardnchiu/mysql-pool` · [ドキュメント](./doc.ja.md)

- **読み書き分離プール** — 読み取り用と書き込み用のプールを別々に持ち、設定オブジェクトまたは `DB_READ_*`／`DB_WRITE_*` 環境変数で設定します。設定オブジェクトで書き込み側を省略すると、読み取り側の設定を使います。
- **チェーン式クエリビルダー** — `table()` から `get()` まで select、where、join、orderBy、limit をつなげて書けます。値は文字列連結ではなく、すべてプレースホルダーでバインドします。
- **1 回のクエリで総件数も取得** — `total()` は `COUNT(*) OVER()` ウィンドウ関数で総件数を付けるため、ページ分割のために COUNT クエリを別に実行する必要がありません。
- **MySQL 関数の許可リスト付き UPSERT** — `NOW()` や `UUID()` など許可リストの関数と一致する値はそのまま SQL に入り、それ以外はすべてパラメーターとしてバインドします。
- **スロークエリの記録と安全な終了** — 20ms を超えたクエリの所要時間と SQL を記録し、`SIGINT`／`SIGTERM` を受け取ると両方のプールを自動で解放します。

## アーキテクチャ

> [アーキテクチャの詳細](./architecture.ja.md)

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
```

## ライセンス

このプロジェクトは [MIT LICENSE](../LICENSE) で公開しています。

## Author

Just [open an issue](https://github.com/pardnio/node-mysql-pool/issues/new) to share an idea.

<a href="https://github.com/pardnio/node-mysql-pool/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/node-mysql-pool&cache_bust=2026-12-26" alt="node-mysql-pool contributors" />
</a>

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
