# 工場との IF 項目と、模擬・実機の切り替え

2026-12-28 作成。**【現状】** は各リポジトリの `main` の内容、**【提案】** は未実装の設計です。
前提は、工場は 1 つ、製造ラインは 2 本 (QDCA10、QDCA10Pro) です。
関連する設計書: [工場クラスタ F への切り替え](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/factory-f-cutover.md)、[ファサードと変換ルール](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/facade-conversion.md)

## 今の IF【現状】

| 向き | トピック |
|---|---|
| 受注 → 生産管理 | `request-production-order`、返事は `response-production-order` |
| 生産管理 → 製造ライン | `request-work-order`、返事は `response-work-order` |
| ファサード → 工場 | `request-factory-job`、返事は `response-factory-job` |
| 工場 → 生産管理、本部 | `dataproduct-process-progress`、`dataproduct-equipment-status`、`dataproduct-warehouse-stock` |

今の返事は、受けたかどうかと理由だけで、完了予定はありません。取消と変更の IF もありません。

## 1. 方針

- 項目ごとに、正本 (正しい値を持つ側) を 1 つにします。生産管理は「受けるか、いつと約束するか、何を発注するか」を決め、工場は「できるか、いつできるか、実際にどうなったか」を返します。
- **工場がない場合は、今の factory のダミーデータで動かします。** 模擬工場は、実機と同じ IF 項目を出します。
- 生産管理は、相手が模擬か実機かで処理を分けません。切り替えるのは factory の中のドライバーだけです。

## 2. 項目ごとの正本

| 項目 | 今【現状】 | 正本 | 工場がないときのダミー値 |
|---|---|---|---|
| 工程の標準時間 | 生産管理の `production.durations-ms`、模擬工場の `factory.sim.*-ms` の 2 か所 | 工場 | 出庫 5 秒、搬送 4 秒、加工 8 秒、仕分け 3 秒 |
| 追加の加工時間 | 部品の `extraSeconds` | 工場 | 今の部品の値 |
| 完了予定 | 生産管理の計算 | 工場 | 標準時間と受付順から計算 |
| 回答納期 (約束) | 生産管理 | 生産管理 | 今のまま |
| 稼働の予定 | なし (常に稼働) | 工場 | 常に稼働 |
| 棚の在庫 | factory の設定 | 工場 | `factory.sim.warehouse` |
| 部品・機材の在庫 | 生産管理が引き当てを計算 | 現物は工場か倉庫、引き当ては生産管理 | 今の初期値 |
| 補充の日数 | 部品ごとの秒数、機材は 180 秒 | 購買の情報 | 今の値 |
| 不良と理由コード | 模擬の結果 | 事実は工場、作り直しの判断は生産管理 | 模擬の結果 |

## 3. IF の追加と変更【提案】

追加する項目は、すべて省略可 (既定値 `null`) にして、古いアプリが読めるようにします。

| IF | 変更 | 項目 |
|---|---|---|
| `dataproduct-factory-capability` (新規) | 工場が標準時間を公開する | `line`、`model`、`process`、`standardMs`、`updatedAt` |
| `dataproduct-factory-calendar` (新規) | 工場が稼働の予定を公開する | `line`、`from`、`to`、`state` |
| `response-factory-job`、`response-work-order` | 予定を返す | `plannedStartAt`、`plannedEndAt` |
| `dataproduct-process-progress` | ラインを足す | `line` |
| `request-work-order-cancel` と返事 (新規) | 着手前の取消。変更は、取消と出し直しにする | `workOrderId`、`reason`、`result` |

共通の決めごと: 時刻は UTC の timestamp-millis、時間はミリ秒、コードは生産管理の `partId` を共通とし、設備のコードへの対応は[ファサードのルール](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/facade-conversion.md)に持ちます。

## 4. 切り替えの設定

| 設定 | 場所 | 値 | 意味 |
|---|---|---|---|
| `FACTORY_DRIVER_QDCA10`、`FACTORY_DRIVER_QDCA10PRO` | factory | `sim` (既定)、実機のドライバー名 | ラインごとに模擬と実機を選ぶ |
| `FACTORY_SITE` | 構築 (`droneshop.sh`) | `B` (既定)、`F` | factory を置くクラスタ |
| `PRODUCTION_FACTORY_VALUES` | production-control | `local` (既定)、`compare`、`factory` | 標準時間と完了予定に、どちらの値を使うか |

`FACTORY_DRIVER_*` と `PRODUCTION_FACTORY_VALUES` は未実装です。`EquipmentDriver` という差し替えの口はありますが、今は模擬ドライバーを直接使っています ([切り替え設計](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/factory-f-cutover.md) 6 章)。

## 5. 切り替えの順番

1. 模擬工場が、3 章の項目をダミー値で出すようにする。利用への影響はありません。
2. 生産管理を `compare` にする。約束には今の値を使い、工場の値との差を記録する。
3. 差が許容の範囲なら `factory` にする。
4. ラインごとに、ドライバーを `sim` から実機に変える。
5. 戻すときは、設定を前の値にする。

## 6. 実機で変える動き

| 今の動き【現状】 | 実機での扱い |
|---|---|
| 在庫が分からない部品は、あるものとする | 「不明」とし、約束しない |
| 予定の 2 倍を超えたら失敗 | 失敗は工場の通知で決める。超過は警告にする |
| 返事がないと 60 秒で再送 | ドライバーでも、同じ指図を 1 回にする |

**実機を使う設定のときに工場とつながらなくても、ダミー値へ自動では切り替えません。** 作れない納期を約束しないように、納期を長めに回答するか、受付を止めます。
