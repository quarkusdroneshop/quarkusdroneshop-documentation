# quarkusdroneshop-homeoffice: 変更の記録 (2026-12-08 〜 2026-12-15)

本社のバックエンド (C サイト)。注文・分析・顧客 (Customer360)・GraphQL を扱う。

出典: このリポジトリのコミット履歴 (2026-12-07 以降、マージコミットを除く)。時刻は、クラスターの表示が UTC、日本時間は UTC+9。

## 主な変更

- 12/08: Quarkus 4.0.1 へ更新。失敗した注文を、Kafka の DLQ トピックに受ける。クラスターのドメインの初期化。
- 12/09〜12/11: GraphQL のタグ、GraphQL スキーマと Customer360 の取得、`quarkus-smallrye-openapi` (`/q/openapi`)。
- 12/13: 読めない Avro のレコードは警告して読み飛ばす。12/14: 分析データのコンシューマーを `commit-strategy=ignore` にし、Pod ごとの古いグループが残らないようにした。

## 運用上の注意

- `BSITE_APICURIO_REGISTRY_URL` は、ConfigMap から Deployment に反映される (tekton 側 `65005e9`)。
- C サイトでは、`itemSalesTotalsByDate` が "System error" のまま (未対応)。

## コミット一覧

| 日付 | コミット | 内容 |
|---|---|---|
| 12/08 | `8f23517` | chore: upgrade to Quarkus 4.0.1 (#6) |
| 12/08 | `e72fe3a` | build: fix Dockerfiles for UBI 10 / fast-jar and use Java 25 runtime images (#7) |
| 12/08 | `2156059` | feat: back failed orders with a Kafka DLQ topic; add cluster-domain initializer |
| 12/09 | `f76b7b0` | API に GraphQL タグを追加 (quarkusdroneshop-homeoffice-graphql) |
| 12/10 | `354783e` | feat(homeoffice): GraphQL スキーマと Customer360 の取得を追加 |
| 12/11 | `01f54f5` | feat(homeoffice): quarkus-smallrye-openapi を追加して /q/openapi を公開 |
| 12/11 | `82e4a03` | fix(homeoffice): テスト時に customer-360 チャンネルを smallrye-testing にする |
| 12/13 | `487dc1f` | fix(homeoffice): 読めない Avro レコードは警告して読み飛ばす |
| 12/14 | `9816943` | 分析データのコンシューマーを commit-strategy=ignore にして、Pod ごとの古いグループが残らないようにする |

## 関連

- 全体のまとめ: [README.md](README.md)
