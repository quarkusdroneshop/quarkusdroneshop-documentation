# 納期遵守分析 (delivery-analytics) の設計 (F-15)

2026-12-26 作成。実装前の案。

## 目的

回答した納期と、実際の完了の差を公開する。経営層と改善担当が、遅れの件数と、時間がかかった工程を見る。過去の分も集計できるようにする (場面2で新しい利用者として追加し、場面6で止めて再開する)。

## 持ち主と置き場所

| 項目 | 内容 |
|---|---|
| ドメイン | Production Control (所有: 生産管理) |
| 計算 | B サイト (DC) の Flink ジョブ 1 本 |
| 定義 | `datamesh-dataproducts` の `dataproduct/dataproduct-delivery-performance`、`sites/bsite/delivery-performance` |
| 画面 | `quarkusdroneshop-homeoffice-ui` に「納期遵守」のページを足す。データは `homeoffice-backend` (C) から取る |

## 入力

| データ | B で読むトピック | 使う項目 |
|---|---|---|
| 注文イベント | `shop-asite.dataproduct-order-events` | `ORDER_PLACED` の `orderId`、`lineItem`、`promisedDueAt`、`deliveryOption` |
| 生産実績 | `dataproduct-production-result` | `lineItemId`、`goodQty`、`completedAt` |
| 工程の進捗 | `dataproduct-process-progress` | `lineItemId`、`process`、`phase`、`occurredAt`、`simulated` |

## 出力

トピック `dataproduct-delivery-performance` (Avro) と、同じ内容の Iceberg の表。

**粒度は明細 (`lineItemId`) にする。** 要件定義書は `orderId` をキーにしているが、注文の明細の数を確実に知る項目がなく、「注文の全部が完了した」を流れの中で判定しにくい。注文単位の値は、画面側で明細をまとめて出す。

| 項目 | 内容 |
|---|---|
| `lineItemId` (キー)、`orderId`、`item` | 明細 |
| `deliveryOption` | 通常、特急 |
| `promisedDueAt`、`completedAt` | 回答した納期、良品が完了した時刻 |
| `delaySeconds` | `completedAt - promisedDueAt`。0 以下は遵守 |
| `processSeconds` | 工程ごとの所要時間 (`工程=秒` をカンマで並べた文字列) |
| `attempts`、`simulated` | 作り直しの回数、模擬製造かどうか |

## 計算の決まり

- 完了は、`goodQty` が 1 の実績とする。不良だけの明細は、作り直しの完了まで出さない
- 所要時間は、工程ごとの開始と完了の差とする。失敗した回の時間も足す
- `promisedDueAt` がない従来の注文は、対象外とする
- 同じ `eventId` は 1 回だけ数える (再送と読み直しへの備え)
- 納期は受付の時点の値と比べる。後から変わった見込みは使わない

## 過去の分と、止めたときの動き

- 初回は `earliest` から読む。遡れるのは入力トピックの保持期間の 7 日まで (2026-12-26 に A、B で確認)
- 止めて再開するときは、保存状態 (savepoint) から続ける。件数の一致は、入力の完了の件数と、出力の件数で確かめる
- SQL を変えると保存状態を引き継げないことがある。その場合は、`earliest` から読み直せるように、出力のキーを `lineItemId` にして上書きできる形にする

## 実装で気をつけること (今日の不具合から)

- Avro の出力には、登録済みのスキーマを `value.avro-confluent.schema` で指定し、必須の列に `NOT NULL` を付ける
- 空になりうる値は、集計で 0 や対象外にする。空のまま `NOT NULL` の列に書くと、ジョブが再起動を繰り返す

## 画面 (homeoffice-ui)

- 遵守率 (件数の割合)、遅れた明細の一覧、工程ごとの平均時間
- 通常と特急、模擬と実機で絞り込む

## 作る順番

1. スキーマとトピックの定義、Console のカタログへの登録
2. Flink の SQL とテスト
3. `homeoffice-backend` の受信と GraphQL
4. `homeoffice-ui` のページ
5. クラスタへの反映 (確認してから)

## 決めていないこと

- 7 日より前の分を、Iceberg の注文の履歴から作り直すか
- A、B の Kafka には認証と認可が設定されていない (2026-12-26 に確認)。利用申請 (F-12) の承認を、接続の制限として効かせるには、設定の追加が要る
- 経営層向けに、日ごとの集計を別に持つか
