# rhdh-plugin-test-report: 変更の記録 (2026-12-08 〜 2026-12-15)

Developer Hub のテストレポートのプラグイン。

出典: このリポジトリのコミット履歴 (2026-12-07 以降、マージコミットを除く)。時刻は、クラスターの表示が UTC、日本時間は UTC+9。

## 主な変更

- 12/08: クラスターのドメインを更新。12/09: ドメインを、ハードコードせず、app-config から読む。

## 運用上の注意

- ドメインが変わっても、プラグインの再ビルドは不要 (app-config を更新する)。

## コミット一覧

| 日付 | コミット | 内容 |
|---|---|---|
| 12/08 | `b6b91bb` | chore: update cluster domains for the current sandboxes |
| 12/09 | `ad4e289` | feat: read cluster domains from app-config instead of hardcoding |

## 関連

- 全体のまとめ: [README.md](README.md)
