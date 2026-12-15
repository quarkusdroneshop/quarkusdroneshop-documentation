# quarkusdroneshop-qdca10pro: 変更の記録 (2026-12-08 〜 2026-12-15)

組み立てライン (QDCA10pro)。B サイト。

出典: このリポジトリのコミット履歴 (2026-12-07 以降、マージコミットを除く)。時刻は、クラスターの表示が UTC、日本時間は UTC+9。

## 主な変更

- 12/08: Quarkus 4.0.1 へ更新。
- 12/09: 購読先を `dataproduct-assembly-dispatch` に切り替え、`ORDERS_IN_REGISTRY_URL` を追加。Kafka トピックの API にタグを追加。

## 運用上の注意

- qdca10 と同じ変更。Flink ジョブの状態に依存する。

## コミット一覧

| 日付 | コミット | 内容 |
|---|---|---|
| 12/08 | `5931a2d` | chore: upgrade to Quarkus 4.0.1 (#2) |
| 12/08 | `a9c78e2` | build: Dockerfile / ArchUnit fixes for Quarkus 4.0.1 (Java 25 images) (#3) |
| 12/09 | `a13fa22` | 購読先を dataproduct-assembly-dispatch に切り替え、ORDERS_IN_REGISTRY_URL を追加 |
| 12/09 | `ad09c5c` | Kafka トピックの API に kafka / kafka-topic タグを追加 |

## 関連

- 全体のまとめ: [README.md](README.md)
