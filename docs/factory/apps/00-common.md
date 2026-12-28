# 新規アプリの共通事項と契約

アプリごとにリポジトリを分けます（2026-12-24 決定）。全体像は [../design.md](../design.md)、要件は [../request.md](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/request.md) です。
**【提案】** はこの設計の案です。

## 1. リポジトリ

| リポジトリ | 配置 | 区分 | 段階 | 設計書 |
| --- | --- | --- | --- | --- |
| `quarkusdroneshop-counter` | クラウド | 既存の改修 | 1 | [counter.md](counter.md) |
| `quarkusdroneshop-production-control`【提案】 | DC | 新規 | 1 | [production-control.md](production-control.md) |
| `quarkusdroneshop-factory`【提案】 | 工場 | 新規 | 1 | [factory.md](factory.md) |
| `quarkusdroneshop-inventory` | B サイト | 既存の改修 (パーツ在庫) | 追加 | [parts-stock.md](parts-stock.md) |

段階2の `demo-console` と `delivery-analytics` は、段階2の設計で扱います。

新規のリポジトリの構成は `quarkusdroneshop-counter` にそろえます: `src/`、`deploy/base`、`argocd/`、`pipeline/`、`docs/`、`catalog-info.yaml`、`mkdocs.yml`。Quarkus の版、`quarkus-messaging-kafka`、`quarkus-apicurio-registry-avro`、Flyway、H2（テスト）も同じです。

## 2. スキーマと契約の置き場所

共有の Java ライブラリは作りません。アプリ間で共有するのは、スキーマと文書だけです。

**現状 (2026-12-25):** スキーマは各アプリの `src/main/resources/avro` にあります。下の表の置き場所への移動、ODCS 契約、CI での一致の確認は、まだです。パーツ在庫のメッセージは [parts-stock.md](parts-stock.md) にまとめます。

| 対象 | 正の置き場所【提案】 | 利用側 |
| --- | --- | --- |
| データプロダクトの Avro と ODCS 契約 | `datamesh-dataproducts/dataproduct/dataproduct-<名前>/{schema,contract}` | 各アプリが `src/main/avro` に写す |
| 指示の Avro（`request-*` / `response-*`） | 受け取る側のリポジトリ `contracts/`（応答は、指示を受け取る側） | 送る側が写す |

- 写しには、元のリポジトリとコミットを記録し、CI で元と一致することを確認します。
- スキーマの登録は、正の置き場所のパイプラインだけが行います。アプリは自動登録しません。
- 互換性は `BACKWARD_TRANSITIVE` です。追加する項目には既定値を付けます。

## 3. 共通の決まり

- 時刻は UTC のエポックミリ秒（`long`、`timestamp-millis`）。
- 色は `WHITE` / `RED`（検出値だけ `BLUE` を含む）。工程は `RETRIEVE` / `TRANSPORT` / `PROCESS` / `SORT`（出庫、搬送、加工、仕分け）。
- `eventId` は、次の文字列の SHA-256（16進）です。区切りは `|`。

| メッセージ | 元の文字列 |
| --- | --- |
| 生産指示 | `request-po|orderId` |
| 生産指示の応答 | `response-po|orderId|result` |
| 製造指示 | `request-wo|workOrderId` |
| 製造指示の応答 | `response-wo|workOrderId|result` |
| 工程進捗 | `progress|workOrderId|process|phase` |
| 設備状態 | `equipment|equipmentId|state|occurredAt` |
| 倉庫在庫 | `stock|slot|updatedAt` |
| 納期見込み | `estimate|key|planVersion|calculatedAt` |
| 生産計画 | `plan|workOrderId|planVersion|status` |
| 生産実績 | `result|workOrderId` |

各リポジトリに、同じ入力と期待値の表（テストベクタ）を置いて、実装のずれを防ぎます。

- 受け取りは「`eventId` を記録 → 処理 → 送信予定を記録」を1つの DB トランザクションにします。送信は outbox の表から行います。
- パースできないメッセージは `<トピック>.dlq` に送り、消費は止めません。
- ヘルスチェックは `/q/health`、指標は `/q/metrics`。ログに個人名を出しません。
- 認証情報は Secret から環境変数で渡し、アプリごとに KafkaUser を分けます（N-06）。

## 4. メッセージ定義【提案】

全メッセージに `eventId`(string) があります。`?` は省略可（null 既定）です。

### 指示（正: 受け取る側）

| トピック / キー | 項目 |
| --- | --- |
| `request-production-order` / `orderId`（正: production-control） | `orderId`、`requestedAt`、`promisedDueAt?`、`deliveryOption`(NORMAL/EXPRESS、既定 NORMAL)、`lines[]{lineItemId, item, extraSeconds(int、既定 0)}` |
| `response-production-order` / `orderId`（正: counter） | `orderId`、`result`(ACCEPTED/REJECTED)、`reason?`(OUT_OF_STOCK/INVALID)、`rejectedLineItemIds[]` |
| `request-work-order` / `workOrderId`（正: factory） | `workOrderId`、`orderId`、`lineItemId`、`color`、`attempt`、`planVersion`、`deliveryOption`、`extraSeconds`、`simulated`(既定 false) |
| `response-work-order` / `workOrderId`（正: production-control） | `workOrderId`、`result`、`reason?`(FORMAT/RANGE) |

在庫不足の拒否は、request.md の E-02 のとおり、該当の明細だけを取消にします。`result=REJECTED` でも、`rejectedLineItemIds` にない明細は受け付け済みです。

### データプロダクト（正: datamesh-dataproducts）

| トピック `dataproduct-…` / キー | 書く人 | 項目 |
| --- | --- | --- |
| `delivery-estimate` / `w{n}-r{n}`（compact） | production-control | `whiteQty`、`redQty`、`acceptable`、`earliestDueAt?`、`calculatedAt`、`expiresAt`、`planVersion` |
| `parts-catalog` / `partId`（compact） | production-control | `partId`、`name`、`category`、`series`(A10/A10PRO)、`price`(decimal)、`extraSeconds`、`attributes`(map)、`requires[]`、`active`、`version` |
| `production-plan` / `workOrderId` | production-control | `workOrderId`、`orderId`、`lineItemId`、`plannedStartAt`、`plannedEndAt`、`planVersion`、`attempt`、`status`(PLANNED/RELEASED/REJECTED/RUNNING/GOOD/DEFECT/FAILED/CANCELLED) |
| `production-result` / `workOrderId` | production-control | `workOrderId`、`orderId`、`lineItemId`、`goodQty`、`defectQty`、`completedAt`、`reworkPlanned`、`failureReason?` |
| `process-progress` / `workOrderId` | factory | `workOrderId`、`orderId`、`lineItemId`、`process`、`phase`(STARTED/COMPLETED/FAILED)、`occurredAt`、`detectedColor?`、`simulated` |
| `equipment-status` / `equipmentId`（compact） | factory | `equipmentId`、`state`(IDLE/BUSY/ERROR)、`errorCode?`、`occurredAt` |
| `warehouse-stock` / `slot`（compact） | factory | `slot`、`color?`(WHITE/RED/BLUE)、`updatedAt` |
| `order-tracking` / `orderId` | counter | `orderId`、`stage`、`estimatedDueAt?`、`deliveryStatus`、`lines[]{lineItemId, state, process?, simulated}` |

`simulated` は、9個を超えて模擬の製造ラインで作る指図です（在庫は別）。
