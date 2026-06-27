# サンプルプロジェクト

<!-- 目的: template-project を利用した完成イメージを示し、各ドキュメントの役割と運用方法を説明する。 -->
<!-- 更新タイミング: テンプレート構成・推奨運用フローが変わったとき -->

---

## サンプルプロジェクトの概要

本ディレクトリは、`template-project/` を実際のプロジェクトに適用した場合の**完成イメージ**を示すためのサンプルです。

ここでは架空のプロジェクト **TaskFlow**（チーム向けタスク管理 Web アプリ）を例に、
各ドキュメントにどのような内容を記載するかを説明します。

`template-project/` 内の各ファイルには、TaskFlow を題材にした **記載例** が含まれています。
新規プロジェクトでは TODO を実内容に置き換え、記載例ブロックは削除してください。

---

## 各ドキュメントの役割

| ドキュメント | 役割 | TaskFlow での記載内容（例） |
|-------------|------|---------------------------|
| README.md | 人間向け入口。概要・環境構築・起動方法 | Node.js / pnpm / PostgreSQL の開発環境、起動手順 |
| AGENTS.md | AI 向け入口。参照順序・行動ルール | ドキュメント優先順位、実装前の確認事項 |
| project_overview.md | ビジネス要件の正 | 背景（スプレッドシート管理の課題）、スコープ、用語集 |
| system_architecture.md | 技術構成の正 | React + Express + PostgreSQL、SendGrid 連携 |
| database.md | DB 設計の正 | users / teams / tasks テーブル、Flyway マイグレーション |
| features/*.md | 機能仕様の正 | タスク作成 API、バリデーション、シーケンス図 |
| decision_log.md | 設計判断の記録 | JWT 認証採用の経緯と理由 |
| coding_guidelines.md | 開発ルールの正 | 命名規則、ESLint/Prettier、Git 運用 |

---

## 推奨される更新フロー

### プロジェクト立ち上げ時

1. `template-project/` を新規リポジトリへコピー
2. `docs/project_overview.md` に背景・目的・スコープを記載
3. `docs/system_architecture.md` に技術スタック・構成図を記載
4. `docs/database.md` に ER 図・テーブル定義を記載
5. `README.md` に開発環境・起動方法を記載
6. `AGENTS.md` をプロジェクト固有のルールに調整

### 機能開発時

1. `docs/features/sample_feature.md` を複製し、`docs/features/{機能名}.md` を作成
2. 機能仕様（入力・出力・API・業務ルール）を記載
3. 実装前に AI エージェントへ feature ドキュメントを参照させる
4. 実装完了後、仕様と実装の整合性を確認

### 設計判断が発生したとき

1. `docs/decision_log.md` の先頭に新しいエントリを追記
2. 検討した案・採用理由・影響範囲を記載
3. 関連する architecture / feature ドキュメントを更新

---

## AI が読む順番

プロジェクト内の `AGENTS.md` に定義された参照順序は以下のとおりです。

```mermaid
flowchart LR
    A[README.md] --> B[project_overview.md]
    B --> C[system_architecture.md]
    C --> D[database.md]
    D --> E[features/]
    E --> F[decision_log.md]
    F --> G[coding_guidelines.md]
```

1. **README.md** — プロジェクト全体像の把握
2. **docs/project_overview.md** — ビジネス要件・スコープの理解
3. **docs/system_architecture.md** — 技術構成の理解
4. **docs/database.md** — データモデルの理解
5. **docs/features/** — 実装対象機能の仕様確認
6. **docs/decision_log.md** — 過去の設計判断の確認
7. **developer/coding_guidelines.md** — コーディングルールの確認

機能開発時は、上記の 1〜4 を読んだうえで、**該当する feature ドキュメント**を重点的に参照してください。

---

## AI への指示方法

仕様変更・機能追加を AI エージェントへ依頼する際は、
[instruction-templates/](../../instruction-templates/) のテンプレートを利用してください。

| テンプレート | 用途 |
|-------------|------|
| spec_change.md | 既存仕様の修正 |
| new_feature.md | 新機能追加 |
| design_decision.md | 設計判断の記録 |
| doc_only.md | ドキュメントのみ更新 |
| implementation.md | 確定仕様の実装 |

---

## 参照

- テンプレート本体: [template-project/](../../template-project/)
- AI 指示テンプレート: [instruction-templates/](../../instruction-templates/)
- テンプレート集の利用方法: [README.md（ルート）](../../README.md)
