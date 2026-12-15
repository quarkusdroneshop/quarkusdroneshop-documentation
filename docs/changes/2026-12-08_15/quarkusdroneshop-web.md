# quarkusdroneshop-web: 変更の記録 (2026-12-08 〜 2026-12-15)

Web の注文画面 (A サイト)。

出典: このリポジトリのコミット履歴 (2026-12-07 以降、マージコミットを除く)。時刻は、クラスターの表示が UTC、日本時間は UTC+9。

## 主な変更

- 12/08: UI の再設計、リワードのページ、注文エラーの扱い、Quarkus 4.0.1、checkstyle と CI、SSE の切断時の終了、ロゴ・favicon、Data Mesh のカード。
- 12/09〜12/10: API の `REST` タグ、`kafka` タグ、OpenAPI (`openapi.yaml/json`)。
- 12/14: reward サービスが動いている間だけ、リワードを表示 (`REWARD_HEALTH_URL`)。OpenAPI に OIDC の `securitySchemes` を反映。

## 運用上の注意

- 起動には、`BSITE_APICURIO_REGISTRY_URL` が要る (ansible の `config` ステージが A サイトに設定する)。

## コミット一覧

| 日付 | コミット | 内容 |
|---|---|---|
| 12/08 | `907694c` | Redesign web UI for Droneshop, add rewards page and order error handling (#6) |
| 12/08 | `ab8b765` | chore: upgrade to Quarkus 4.0.1 (#7) |
| 12/08 | `c2adf36` | build: fix Dockerfiles for UBI 10 / fast-jar and use Java 25 runtime images (#8) |
| 12/08 | `4250b15` | fix: pass checkstyle and run tests without Docker in CI (#9) |
| 12/08 | `5002be2` | fix: stop SSE streams when the client disconnects (#10) |
| 12/08 | `7147ddb` | feat(web): update logo/favicons and add Data Mesh card to the about section (#11) |
| 12/09 | `1722989` | Web のロゴ/favicon と CSS・テンプレートの更新 |
| 12/09 | `0e8e42c` | Kafka トピックの API に kafka / kafka-topic タグを追加 |
| 12/09 | `e81c4b4` | API に REST タグを追加 (quarkusdroneshop-web-api) |
| 12/10 | `5e963be` | feat(web): OpenAPI 定義 (openapi.yaml / openapi.json) を追加し、画面と設定を調整 |
| 12/14 | `aac601c` | feat(web): reward サービスが動いている間だけ、リワードを表示する (REWARD_HEALTH_URL) |
| 12/14 | `6f3aea7` | openapi: OIDC の securitySchemes (SecurityScheme / openIdConnect) を、定義に反映 |

## 関連

- 全体のまとめ: [README.md](README.md)
