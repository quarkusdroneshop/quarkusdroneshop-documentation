# quarkusdroneshop-inventory: 変更の記録 (2026-12-08 〜 2026-12-15)

在庫 (B サイト)。Debezium の outbox の元。

出典: このリポジトリのコミット履歴 (2026-12-07 以降、マージコミットを除く)。時刻は、クラスターの表示が UTC、日本時間は UTC+9。

## 主な変更

- 12/08: Quarkus 4.0.1 へ更新。起動時に、初期在庫を `component-stock` のデータプロダクトへ発行。
- 12/09: Kafka トピックの API に `kafka` / `kafka-topic` タグを追加。

## 運用上の注意

- outbox のテーブルは、Debezium (`inventory-outbox-connector-v6`) が読む。論理スロット `inventory_outbox_slot_v6` は、Patroni の永続スロットに登録してある (ansible `8d714b3`)。

## コミット一覧

| 日付 | コミット | 内容 |
|---|---|---|
| 12/08 | `6399d82` | chore: upgrade to Quarkus 4.0.1 (#3) |
| 12/08 | `2405396` | build: Dockerfile / ArchUnit fixes for Quarkus 4.0.1 (Java 25 images) (#4) |
| 12/08 | `d795fe3` | feat: publish initial stock to the component-stock data product on startup |
| 12/09 | `7fef988` | Kafka トピックの API に kafka / kafka-topic タグを追加 |

## 関連

- 全体のまとめ: [README.md](README.md)
