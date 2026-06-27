# 実装依頼テンプレート

<!-- 目的: 確定済みの feature ドキュメントに基づき実装のみを依頼するためのテンプレート。 -->
<!-- 更新タイミング: 指示フォーマットの変更時 -->

---

以下をコピーし、`（ ）` 内を置き換えて送信してください。

---

```
docs/features/（機能名）.md に記載された仕様どおりに実装してください。

【参照ドキュメント】
- docs/features/（機能名）.md（仕様の正）
- developer/coding_guidelines.md（コーディング規約）
- docs/database.md（DB 利用時）
- docs/system_architecture.md（構成確認時）

【実装範囲】
- （例: POST /api/teams/:teamId/tasks エンドポイント）
- （例: バリデーション、DB 保存、通知送信）

【触らないもの】
- 仕様書に記載のない機能
- 無関係なファイル・リファクタリング

【完了条件】
- [ ] feature ドキュメントの仕様をすべて満たしている
- [ ] coding_guidelines.md に従っている
- [ ] ドキュメントと実装に差異がある場合は報告している

【ルール】
- 仕様書に存在しない機能は独断で追加しない
- 実装前に docs/features/（機能名）.md を確認すること
- 不明点は推測せず質問すること
- 変更は最小単位で行うこと
```

---

## 記載例

```
docs/features/task_create.md に記載された仕様どおりに実装してください。

【参照ドキュメント】
- docs/features/task_create.md
- developer/coding_guidelines.md
- docs/database.md

【実装範囲】
- POST /api/teams/:teamId/tasks
- バリデーション（title 必須、dueDate は今日以降）
- tasks テーブルへの INSERT
- 担当者設定時の SendGrid 通知

【ルール】
- 仕様書にない機能は追加しない
- 実装とドキュメントに差異があれば報告すること
```
