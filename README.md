# ドキュメント標準化テンプレート

<!-- 目的: このリポジトリ（テンプレート集）の利用方法を人間向けに説明する入口ドキュメント。 -->
<!-- 更新タイミング: テンプレート構成・利用手順・推奨運用が変わったとき -->

---

## 概要

### このリポジトリの目的

生成 AI を活用したシステム開発において、**必要最小限のドキュメント構成**を標準化し、
誰でも同じ形式でプロジェクトドキュメントを立ち上げられるようにするためのテンプレート集です。

### 想定利用者

- 新規プロジェクトを立ち上げる開発リーダー・エンジニア
- Cursor や各種 AI エージェントを開発に活用するチーム
- ドキュメント管理のルールを統一したい組織

### 解決したい課題

- プロジェクトごとにドキュメント構成がバラバラになり、AI に渡す情報が不統一になる
- 仕様書の作成・保守コストが高く、実装との乖離が発生する
- 「どのファイルを最初に読めばよいか」がチームメンバー間で共有されていない
- AI エージェントが推測で実装してしまい、意図しない仕様変更が起きる

---

## 特徴

- **最小構成のドキュメント管理** — 8 ファイル + 機能別ドキュメントで必要十分な仕様をカバー
- **AI と人間の役割分離** — `README.md`（人間向け）と `AGENTS.md`（AI 向け）を入口として分離
- **保守コストの削減** — 章構成を統一し、更新対象を明確化
- **Cursor や各種 AI エージェントとの親和性** — 参照順序・行動ルールを AGENTS.md で定義

---

## クイックスタート

1. `template-project/` フォルダをコピーする
2. 新規リポジトリのルートへ配置する
3. `docs/project_overview.md` を編集し、プロジェクトの背景・目的・スコープを記載する
4. `AGENTS.md` をプロジェクトのルールに合わせて調整する
5. `docs/features/` に機能仕様書を追加する（`sample_feature.md` を複製して使用）
6. （任意）`instruction-templates/` もコピーし、AI への指示文作成に利用する

```bash
# コピー例（Linux / macOS）
cp -r template-project/ /path/to/your-new-repo/

# コピー例（Windows PowerShell）
Copy-Item -Recurse template-project\ C:\path\to\your-new-repo\
```

配置後は `template-project/` というフォルダ名を削除し、中身をリポジトリルートに展開してください。

---

## ディレクトリ構成

```
/
├── README.md                    # 本リポジトリの説明書（人間向け）
├── AGENTS.md                    # テンプレート集を保守する AI 向け指示書
│
├── template-project/            # 新規プロジェクトへコピーする完成形テンプレート
│   ├── README.md
│   ├── AGENTS.md
│   ├── docs/
│   │   ├── project_overview.md
│   │   ├── system_architecture.md
│   │   ├── database.md
│   │   ├── features/
│   │   │   └── sample_feature.md
│   │   └── decision_log.md
│   └── developer/
│       └── coding_guidelines.md
│
├── instruction-templates/       # AI への指示文テンプレート
│   ├── README.md
│   ├── generic.md
│   ├── spec_change.md
│   ├── new_feature.md
│   ├── design_decision.md
│   ├── doc_only.md
│   └── implementation.md
│
└── examples/
    └── sample-project/
        └── README.md            # テンプレート利用の完成イメージ
```

---

## テンプレート一覧

| ファイル | 配置 | 用途 |
|---------|------|------|
| README.md | プロジェクトルート | プロジェクト概要・起動方法（人間向け入口） |
| AGENTS.md | プロジェクトルート | AI 向け作業指示・参照順序 |
| project_overview.md | docs/ | 背景・目的・スコープ・用語集 |
| system_architecture.md | docs/ | システム構成・技術スタック |
| database.md | docs/ | DB 設計・ER 図・命名規則 |
| sample_feature.md | docs/features/ | 機能仕様書のテンプレート |
| decision_log.md | docs/ | 設計判断履歴 |
| coding_guidelines.md | developer/ | コーディング規約 |

### AI 指示テンプレート

| ファイル | 用途 |
|---------|------|
| [instruction-templates/](instruction-templates/) | AI への仕様変更・機能追加依頼用テンプレート集 |

---

## 推奨運用

- **README.md** は人間向け入口とする（プロジェクト参加・環境構築・ドキュメント一覧）
- **AGENTS.md** は AI 向け入口とする（参照順序・行動ルール・禁止事項）
- 機能単位で `docs/features/{機能名}.md` を作成する
- 設計判断は `docs/decision_log.md` に残す
- ドキュメントを正とし、実装との差異がある場合は実装を確認のうえ報告する
- 仕様変更・機能追加の依頼は [instruction-templates/](instruction-templates/) のテンプレートを利用する

詳細な完成イメージは [examples/sample-project/README.md](examples/sample-project/README.md) を参照してください。
