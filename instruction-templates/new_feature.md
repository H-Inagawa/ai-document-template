# 新機能追加テンプレート

<!-- 目的: 新機能の feature ドキュメント作成と実装を依頼するためのテンプレート。 -->
<!-- 更新タイミング: 指示フォーマットの変更時 -->

---

以下をコピーし、`（ ）` 内を置き換えて送信してください。

---

```
新機能「（機能名）」を追加してください。

【前提】
- docs/project_overview.md のスコープを確認し、対象外でないか確認すること
- docs/features/sample_feature.md を複製して docs/features/（ファイル名）.md を作成すること
- 不明点は推測せず質問すること

【機能概要】
（1〜2 文で機能の目的を記載）

【仕様（案）】
- 入力: （入力項目と制約）
- 出力: （画面表示 / API レスポンス / 通知など）
- 業務ルール: （ビジネス上の制約）
- API: （メソッド、パス、認証の概要）
- DB: （利用・追加テーブル）

【作業手順】
1. docs/features/（ファイル名）.md を作成し、仕様を記載
2. 必要に応じて docs/database.md / docs/system_architecture.md を更新
3. 設計判断が発生した場合は docs/decision_log.md を更新
4. 仕様確定後に実装

【作業範囲】
- [ ] docs/features/（ファイル名）.md（新規）
- [ ] docs/database.md（該当時）
- [ ] docs/system_architecture.md（該当時）
- [ ] docs/decision_log.md（設計判断時）
- [ ] 実装（該当時）

【ルール】
- 仕様書に存在しない機能は独断で追加しない
- 実装前に feature ドキュメントを確認すること
- 無関係なファイルは変更しないこと
```

---

## 記載例

```
新機能「タスク一括インポート」を追加してください。

【前提】
- docs/project_overview.md のスコープを確認すること

【機能概要】
CSV ファイルからタスクを一括登録する。

【仕様（案）】
- 入力: CSV（title, assigneeEmail, dueDate）、最大 100 行
- 出力: 登録成功件数、エラー行の一覧
- API: POST /api/teams/:teamId/tasks/import
- DB: tasks テーブルへ INSERT

【作業手順】
1. docs/features/task_import.md を作成
2. 仕様確定後に実装
```
