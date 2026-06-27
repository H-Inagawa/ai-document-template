# プロジェクト名

<!-- 目的: プロジェクト全体の入口となるドキュメント。初めて参加するメンバーや AI エージェントが最初に読むファイル。 -->
<!-- 更新タイミング: プロジェクト構成・開発環境・起動方法・ドキュメント構成が変わったとき -->

---

## プロジェクト概要

<!-- このプロジェクトが何を提供するか、1〜3 文で簡潔に記載する -->

TODO: プロジェクト名と概要を記載する。

> **記載例**
>
> **TaskFlow** は、中小規模チーム向けのタスク管理 Web アプリケーションです。
> タスクの作成・担当者割り当て・進捗確認をブラウザ上で行え、
> チーム内の作業状況を可視化することを目的としています。

---

## システム概要

<!-- システムの全体像を短く説明する。詳細は docs/system_architecture.md を参照 -->

TODO: システムの目的・主要機能・利用者を記載する。

> **記載例**
>
> フロントエンド（React）と REST API（Node.js）で構成される Web アプリケーションです。
> 主要機能はユーザー認証、タスク CRUD、チーム管理、通知です。
> 利用者は一般ユーザー（メンバー）と管理者（チームオーナー）の 2 ロールです。

詳細は [docs/system_architecture.md](docs/system_architecture.md) を参照。

---

## ディレクトリ構成

<!-- リポジトリの主要ディレクトリと役割を示す -->

```
/
├── README.md                 # プロジェクト入口（本ファイル）
├── AGENTS.md                 # AI エージェント向け作業指示書
├── docs/                     # 仕様・設計ドキュメント
│   ├── project_overview.md   # プロジェクト概要
│   ├── system_architecture.md # システムアーキテクチャ
│   ├── database.md           # データベース設計
│   ├── features/             # 機能別仕様書
│   └── decision_log.md       # 設計判断履歴
└── developer/                # 開発者向けガイド
    └── coding_guidelines.md  # コーディング規約
```

TODO: ソースコードディレクトリ（例: `src/`, `app/` など）が追加されたら本節を更新する。

> **記載例**
>
> ```
> /
> ├── apps/
> │   ├── web/          # フロントエンド（React）
> │   └── api/          # バックエンド（Node.js / Express）
> ├── packages/
> │   └── shared/       # 共通型定義・ユーティリティ
> └── infra/            # インフラ定義（Docker, Terraform 等）
> ```

---

## 開発環境

<!-- 開発に必要なツール・バージョン・前提条件を記載する -->

| 項目 | バージョン / 備考 |
|------|-------------------|
| OS | TODO |
| ランタイム | TODO |
| パッケージマネージャ | TODO |
| データベース | TODO |
| その他 | TODO |

> **記載例**
>
> | 項目 | バージョン / 備考 |
> |------|-------------------|
> | OS | Windows 11 / macOS 14 以降 |
> | ランタイム | Node.js 20 LTS |
> | パッケージマネージャ | pnpm 9.x |
> | データベース | PostgreSQL 16（Docker で起動） |
> | その他 | Docker Desktop, Git 2.x |

---

## 起動方法

<!-- ローカル環境でアプリケーションを起動する手順を記載する -->

```bash
# TODO: 依存関係のインストール
# TODO: 環境変数の設定
# TODO: 起動コマンド
```

> **記載例**
>
> ```bash
> # 依存関係のインストール
> pnpm install
>
> # 環境変数の設定
> cp apps/api/.env.example apps/api/.env
> cp apps/web/.env.example apps/web/.env
>
> # DB 起動
> docker compose up -d db
>
> # マイグレーション
> pnpm --filter api db:migrate
>
> # 開発サーバー起動（API: :3000, Web: :5173）
> pnpm dev
> ```

---

## ドキュメント一覧

<!-- 各ドキュメントの役割と参照タイミングを一覧化する -->

| ドキュメント | 内容 |
|-------------|------|
| [AGENTS.md](AGENTS.md) | AI エージェント向け作業指示書 |
| [docs/project_overview.md](docs/project_overview.md) | プロジェクト概要・背景・スコープ |
| [docs/system_architecture.md](docs/system_architecture.md) | システム構成・技術スタック |
| [docs/database.md](docs/database.md) | データベース設計 |
| [docs/features/](docs/features/) | 機能別仕様書 |
| [docs/decision_log.md](docs/decision_log.md) | 設計判断履歴 |
| [developer/coding_guidelines.md](developer/coding_guidelines.md) | コーディング規約 |

TODO: テンプレート集リポジトリから `instruction-templates/` もコピーした場合は、
`instruction-templates/README.md` を AI への指示文作成に利用する。

---

## 開発フロー

<!-- 機能開発・修正・リリースの基本的な流れを記載する -->

1. 関連ドキュメント（`docs/features/` など）を確認する
2. 機能ブランチを作成する
3. 実装・テストを行う
4. 仕様変更があればドキュメントを更新する
5. 設計判断が発生した場合は `docs/decision_log.md` を更新する
6. プルリクエストを作成し、レビューを受ける
7. マージ後、必要に応じてリリースする

TODO: ブランチ戦略・レビュー要件・CI 手順など、プロジェクト固有のルールを追記する。

> **記載例**
>
> - ブランチ: `main`（本番）/ `develop`（開発）/ `feature/{チケット番号}-{概要}`
> - PR には最低 1 名のレビュー承認が必要
> - PR マージ時に GitHub Actions で lint・テスト・ビルドが自動実行される
> - `develop` へのマージ後、ステージング環境へ自動デプロイされる
