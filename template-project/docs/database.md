# データベース概要

<!-- 目的: データベース設計の正とする。テーブル定義・ER 図・命名規則・マイグレーション方針を管理する。 -->
<!-- 更新タイミング: テーブル追加・変更・インデックス変更・マイグレーション方針変更時 -->

---

## データベース概要

<!-- 使用 DBMS・文字コード・照合順序・接続方式などの基本情報を記載する -->

| 項目 | 値 |
|------|-----|
| DBMS | TODO |
| バージョン | TODO |
| 文字コード | TODO |
| スキーマ | TODO |

> **記載例**
>
> | 項目 | 値 |
> |------|-----|
> | DBMS | PostgreSQL |
> | バージョン | 16.x |
> | 文字コード | UTF-8 |
> | スキーマ | `public`（アプリ用）/ `migration`（Flyway 管理用） |

---

## ER 図

<!-- テーブル間の関係を Mermaid の erDiagram で示す。実テーブルに合わせて更新する -->

```mermaid
erDiagram
    users ||--o{ orders : places
    orders ||--|{ order_items : contains
    products ||--o{ order_items : "ordered in"

    users {
        bigint id PK
        varchar email
        varchar name
        timestamp created_at
    }

    orders {
        bigint id PK
        bigint user_id FK
        varchar status
        timestamp created_at
    }

    order_items {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
    }

    products {
        bigint id PK
        varchar name
        decimal price
    }
```

TODO: 実際の ER 図に置き換える。

> **記載例（TaskFlow の場合）**
>
> ```mermaid
> erDiagram
>     users ||--o{ team_members : belongs
>     teams ||--o{ team_members : has
>     teams ||--o{ tasks : contains
>     users ||--o{ tasks : assigned
>
>     users {
>         bigint id PK
>         varchar email UK
>         varchar name
>         varchar password_hash
>         timestamp created_at
>     }
>     teams {
>         bigint id PK
>         varchar name
>         bigint owner_id FK
>     }
>     tasks {
>         bigint id PK
>         bigint team_id FK
>         bigint assignee_id FK
>         varchar title
>         text description
>         varchar status
>         date due_date
>     }
> ```

---

## テーブル一覧

<!-- 全テーブルの概要を一覧化する -->

| テーブル名 | 説明 | 備考 |
|-----------|------|------|
| TODO | TODO | |

> **記載例**
>
> | テーブル名 | 説明 | 備考 |
> |-----------|------|------|
> | `users` | ユーザーアカウント | 認証情報を保持 |
> | `teams` | チーム | タスクの所属単位 |
> | `team_members` | チームとユーザーの中間テーブル | ロール（member / owner）を保持 |
> | `tasks` | タスク | ステータスは `todo` / `in_progress` / `done` |
> | `task_comments` | タスクへのコメント | 論理削除なし |

---

## テーブル定義テンプレート

<!-- 新規テーブル追加時は以下の形式で定義を追記する -->

## テーブル名

### 目的

<!-- このテーブルが保持するデータの目的・ライフサイクルを記載する -->

TODO: テーブルの目的を記載する。

### カラム一覧

| カラム | 型 | NULL | PK | 説明 |
|-------|----|------|----|------|
| TODO | TODO | TODO | TODO | TODO |

### 関連テーブル

<!-- 外部キーで参照する・されるテーブルを記載する -->

TODO: 関連テーブルを記載する。

### 備考

<!-- インデックス・制約・運用上の注意点などを記載する -->

TODO: 備考を記載する。

> **記載例（`tasks` テーブル）**
>
> ### 目的
>
> チームに属するタスク情報を保持する。作成から完了までのライフサイクルを管理する。
>
> ### カラム一覧
>
> | カラム | 型 | NULL | PK | 説明 |
> |-------|----|------|----|------|
> | `id` | BIGSERIAL | NO | YES | タスク ID |
> | `team_id` | BIGINT | NO | | 所属チーム（`teams.id` 参照） |
> | `assignee_id` | BIGINT | YES | | 担当者（`users.id` 参照、未割当は NULL） |
> | `title` | VARCHAR(200) | NO | | タスクタイトル |
> | `description` | TEXT | YES | | 詳細説明 |
> | `status` | VARCHAR(20) | NO | | `todo` / `in_progress` / `done` |
> | `due_date` | DATE | YES | | 期限日 |
> | `created_at` | TIMESTAMPTZ | NO | | 作成日時 |
> | `updated_at` | TIMESTAMPTZ | NO | | 更新日時 |
>
> ### 関連テーブル
>
> - `teams` — `team_id` で参照（多対 1）
> - `users` — `assignee_id` で参照（多対 1）
> - `task_comments` — `tasks.id` を参照される（1 対多）
>
> ### 備考
>
> - `status` には CHECK 制約で 3 値のみ許可
> - `team_id` + `status` に複合インデックス（一覧取得用）

---

## インデックス

<!-- パフォーマンス目的で作成するインデックスを一覧化する -->

| テーブル | インデックス名 | カラム | 種別 | 目的 |
|---------|---------------|--------|------|------|
| TODO | TODO | TODO | TODO | TODO |

> **記載例**
>
> | テーブル | インデックス名 | カラム | 種別 | 目的 |
> |---------|---------------|--------|------|------|
> | `users` | `idx_users_email` | `email` | UNIQUE | ログイン時の検索 |
> | `tasks` | `idx_tasks_team_status` | `team_id`, `status` | BTREE | チーム内タスク一覧 |
> | `tasks` | `idx_tasks_due_date` | `due_date` | BTREE | 期限超過バッチ |

---

## 命名規則

<!-- テーブル・カラム・インデックス・制約の命名規則を記載する -->

| 対象 | 規則 | 例 |
|------|------|-----|
| テーブル | TODO（例: 複数形スネークケース） | `users` |
| カラム | TODO（例: スネークケース） | `created_at` |
| 主キー | TODO | `id` |
| 外部キー | TODO（例: `{参照テーブル単数}_id`） | `user_id` |
| インデックス | TODO | `idx_users_email` |

> **記載例**
>
> | 対象 | 規則 | 例 |
> |------|------|-----|
> | テーブル | 複数形スネークケース | `team_members` |
> | カラム | スネークケース | `due_date` |
> | 主キー | `id`（BIGSERIAL） | `id` |
> | 外部キー | `{参照テーブル単数}_id` | `team_id` |
> | インデックス | `idx_{テーブル}_{カラム}` | `idx_tasks_due_date` |

---

## マイグレーション方針

<!-- スキーマ変更の手順・ツール・ロールバック方針を記載する -->

- TODO: 使用するマイグレーションツール（例: Flyway, Liquibase, Prisma Migrate）
- TODO: マイグレーションファイルの命名規則
- TODO: 本番適用前の確認手順
- TODO: ロールバック方針

> **記載例**
>
> - マイグレーションツール: Flyway
> - ファイル命名: `V{連番}__{説明}.sql`（例: `V003__add_tasks_table.sql`）
> - 本番適用前: ステージング環境でマイグレーション実行 → アプリ動作確認 → 本番適用
> - ロールバック: 原則として down マイグレーションは作成せず、新規 up マイグレーションで修正する
> - 破壊的変更（カラム削除等）は事前に `decision_log.md` に記録する
