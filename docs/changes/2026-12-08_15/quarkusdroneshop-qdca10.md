# quarkusdroneshop-qdca10: 変更の記録 (2026-12-08 〜 2026-12-15)

組み立てライン (QDCA10)。B サイト。

出典: このリポジトリのコミット履歴 (2026-12-07 以降、マージコミットを除く)。時刻は、クラスターの表示が UTC、日本時間は UTC+9。

## 主な変更

- 12/08: Quarkus 4.0.1 へ更新。
- 12/09: 購読先を `dataproduct-assembly-dispatch` に切り替え、`ORDERS_IN_REGISTRY_URL` を追加。Kafka トピックの API にタグを追加。

## 運用上の注意

- 購読先のトピックは、Flink ジョブ (Assembly Order Work) が作る。ジョブが止まっていると、QDCA に注文が届かない。

## コミット一覧

| 日付 | コミット | 内容 |
|---|---|---|
| 12/08 | `14200c1` | chore: upgrade to Quarkus 4.0.1 (#3) |
| 12/08 | `9394a79` | build: Dockerfile / ArchUnit fixes for Quarkus 4.0.1 (Java 25 images) (#4) |
| 12/09 | `306951a` | 購読先を dataproduct-assembly-dispatch に切り替え、ORDERS_IN_REGISTRY_URL を追加 |
| 12/09 | `a60462a` | Kafka トピックの API に kafka / kafka-topic タグを追加 |

## 関連

- 全体のまとめ: [README.md](README.md)
