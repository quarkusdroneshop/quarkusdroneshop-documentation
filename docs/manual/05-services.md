# 5. マイクロサービス一覧

[目次へ](README.md)

## 画面のあるサービス

| サービス | サイト | 技術 | 内容 | 主な受信 | 主な送信 |
|---|---|---|---|---|---|
| quarkusdroneshop-web | A | Quarkus | ショップ、見積り、会場注文の画面と、注文受付 API。状況を画面へ通知します | `web-updates`、`loyalty-updates`、`rewards`、部品カタログ・納期見込み・在庫のデータプロダクト | `orders-in` |
| quarkusdroneshop-production-control | B | Quarkus | 生産管理の画面。在庫の引き当て、製造の計画、指示 | `request-production-order`、`response-work-order`、工場の進み具合・設備・倉庫のデータプロダクト | `request-work-order`、`response-production-order`、部品カタログ・納期見込み・生産計画・生産実績のデータプロダクト |
| quarkusdroneshop-homeoffice-ui | C | React | 本部のダッシュボードの画面 | GraphQL (homeoffice) | 在庫の補充や再実行の依頼 (GraphQL) |
| quarkusdroneshop-homecustomer-ui | C | React | 顧客プロファイルの画面 | GraphQL (homeoffice) | なし |

## 画面のないサービス

| サービス | サイト | 内容 |
|---|---|---|
| quarkusdroneshop-counter | A | 注文を受けて PostgreSQL に記録し、製造の完了を web に知らせます |
| quarkusdroneshop-qdca10 | B | QD-A10 シリーズの製造の受け口。生産管理と工場の方式では、ほかのサービスとの間を取り持ちます |
| quarkusdroneshop-qdca10pro | B | QD-A10 Pro シリーズの製造の受け口 |
| quarkusdroneshop-inventory | B | 部品と機材の在庫を管理します。消費と補充を受けて、在庫数を公開します |
| quarkusdroneshop-factory | B (将来は F) | 模擬工場。出庫、搬送、加工、仕分けの4工程を模擬して、結果を公開します |
| quarkusdroneshop-homeoffice | C | 注文と売上を集計する GraphQL API。homeoffice-ui と homecustomer-ui が使います |
| quarkusdroneshop-reward | B | リワード (ポイント) を扱います |

## データの流れ

```
お客様 ─▶ web ─▶ orders-in ─▶ counter
                                 │
                                 ▼
                       production-control ◀─▶ inventory (在庫)
                                 │
                       qdca10 / qdca10pro ─▶ factory (模擬)
                                 │
             状況・実績はデータプロダクトで公開
                  │                        │
                  ▼                        ▼
             web (注文状況)        homeoffice ─▶ homeoffice-ui / homecustomer-ui
```

図は概略です。サイトをまたぐデータは、データプロダクト (Kafka のトピックと Flink のジョブ) を通ります。詳しくは [コンポーネント詳細](../components.md) を参照してください。
