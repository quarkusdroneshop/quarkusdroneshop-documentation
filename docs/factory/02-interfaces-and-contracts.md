# インターフェースとデータ契約（たたき台）

> `request.md` にマージするための下書きです。対象は「進め方」の段階1です。状態と異常系の番号（E-xx）は `01-scenario-and-states.md` を参照します。
> **【仮】** は、こちらで置いた案です。末尾の「マージ先」は、マージ後に削除します。

## 共通の決まり

- データプロダクトと指示は、すべて Kafka で渡します。工場との間は AMQ Broker を経由します。
- 指示を Kafka にする理由は、回線が切れても指示が失われず、復旧後に届くためです【仮】。
- 時刻は UTC のエポックミリ秒とします。
- すべてのメッセージに `eventId` を付けます。利用側は `eventId` で重複を除きます。
- `eventId` は、元の事象の内容から決まる値にします（再処理しても同じ値になる）。
- 共通キーの項目名は `orderId`（注文番号）、`lineItemId`（明細番号）、`workOrderId`（製造指図番号）とします。
- データ形式は Avro とし、Apicurio Registry に登録します。

## 指示（データプロダクトではないもの）

指示は、送る側と受ける側の2者だけの取り決めです。カタログでの利用申請の対象にしません。

| トピック【仮】 | 向き | キー | 主な項目 |
| --- | --- | --- | --- |
| `request-production-order` | 受注 → 生産管理 | `orderId` | `eventId`、`orderId`、`requestedAt`、`promisedDueAt`（省略可）、明細の配列（`lineItemId`、`item`） |
| `response-production-order` | 生産管理 → 受注 | `orderId` | `eventId`、`orderId`、`result`（受付／拒否）、`reason`、拒否した `lineItemId` |
| `request-work-order` | 生産管理 → 製造 | `workOrderId` | `eventId`、`workOrderId`、`orderId`、`lineItemId`、`color`（白／赤）、`attempt`（何回目か）、`planVersion` |
| `response-work-order` | 製造 → 生産管理 | `workOrderId` | `eventId`、`workOrderId`、`result`（受付／拒否）、`reason` |

- **二重実行の防止:** 生産管理は `orderId`、製造は `workOrderId` を記録し、受け付け済みの指示は実行せずに前回の結果を返します（F-09、E-06）。
- **再送:** 60秒以内に応答がない指示は、同じ内容で再送します【仮】。回線が切れている間は、復旧を待ちます。
- **拒否の理由:** 在庫不足（E-02）、形式の不一致、値の範囲外（E-05）を区別します。

## データプロダクト

トピック名は、既成デモに合わせて `dataproduct-<名前>` とします。

| データプロダクト | トピック【仮】 | キー | 必須項目 | 鮮度の目標【仮】 |
| --- | --- | --- | --- | --- |
| 注文 | `dataproduct-order-events`（既存） | `orderId` | 既存の形式。`promisedDueAt` を省略可で追加 | 5秒 |
| 納期見込み | `dataproduct-delivery-estimate` | 白の数と赤の数 | `whiteQty`、`redQty`、`acceptable`、`earliestDueAt`、`calculatedAt`、`expiresAt`、`planVersion` | 計画の変更から5秒 |
| 生産計画 | `dataproduct-production-plan` | `workOrderId` | `orderId`、`lineItemId`、`plannedStartAt`、`plannedEndAt`、`planVersion`、`status` | 5秒 |
| 生産実績 | `dataproduct-production-result` | `workOrderId` | `orderId`、`lineItemId`、`goodQty`、`defectQty`、`completedAt`、`reworkPlanned`（作り直すか） | 5秒 |
| 工程進捗 | `dataproduct-process-progress` | `workOrderId` | `process`（出庫／搬送／加工／仕分け）、`phase`（開始／完了／失敗）、`occurredAt`、`detectedColor`（仕分けのみ） | 5秒（N-02） |
| 設備状態 | `dataproduct-equipment-status` | 設備 ID | `state`、`errorCode`、`occurredAt` | 5秒 |
| 倉庫在庫【追加の提案】 | `dataproduct-warehouse-stock` | 棚の位置 | `color`（空きは null）、`updatedAt` | 5秒 |
| 注文追跡 | `dataproduct-order-tracking` | `orderId` | `stage`、`estimatedDueAt`、`deliveryStatus`、明細ごとの状態 | 5秒 |
| 納期遵守分析 | Iceberg の表 | `orderId` | `promisedDueAt`、`completedAt`、`delaySeconds`、工程ごとの所要時間 | 5分 |

- **倉庫在庫:** 在庫がない注文を受け付けないために必要です。所有は製造ドメインとします。追加する場合、データプロダクトは9つになります。
- **在庫の引き当て:** 生産管理が「倉庫在庫」から引き当て済みの数を引いて、受付可否を決めます。どの棚から出すかは製造が決めます。
- **納期見込みの単位:** 色の違う明細を含む注文に答えるため、品目ごとではなく、白と赤の数の組み合わせごとに公開します。合計9個までなら54通りです。

### クラスター間の転送

`request.md` の転送対象に、次を追加します。

| 向き | 追加するもの |
| --- | --- |
| クラウド → DC | `request-production-order` |
| DC → クラウド | `response-production-order` |
| DC ↔ 工場 | `request-work-order` と応答、工程進捗、設備状態、倉庫在庫 |

## データ契約

データプロダクトごとに、ODCS 形式の契約を1ファイル作り、スキーマと同じ Git の場所で管理します。

| 契約に書くこと | 内容 |
| --- | --- |
| 所有者と連絡先 | ドメインと担当 |
| 項目 | 意味、型、必須かどうか、キー |
| 品質の条件 | キーが欠けていない、数量は0以上、完了は開始より後、など |
| 鮮度の目標 | 上の表の値 |
| 利用条件 | 利用できるドメインと目的 |
| 版と廃止予定 | 互換性のない変更は、版を上げて並行公開する |

### 公開前の検査（G-01、G-02）

1. 契約の必須事項がそろっていること。
2. スキーマが Apicurio の互換性の規則を満たすこと。
3. 契約の項目が、直前の版から削除も改名もされていないこと。
4. 止める場合は、利用申請の記録から、影響を受ける利用者を表示すること。

検査3が必要な理由は、Avro の互換性の検査だけでは、項目の削除や、既定値を持つ項目の改名が通る場合があるためです。場面3はこの検査で止めます。

## 既成ドローンショップとの接続

既成アプリの現在の流れは次のとおりです。

- web は `orders-in` に注文を送ります。
- counter は注文を記録し、`dataproduct-order-events` の完了イベントで状態を更新して、`web-updates` で画面に知らせます。
- Flink は `orders-in`、`orders-up`、`eighty-six` から「注文」を作ります。

`qdca10` と `qdca10pro` を止めるため、受注ドメインに変換サービス（以下、接続アダプター）を追加します【仮】。

| 接続アダプターの入力 | 出力 | 形式の条件 |
| --- | --- | --- |
| 生産実績（良品） | `orders-up` | `orderId`、`lineItemId`、`item`、`name`、`timestamp`、`madeBy` |
| 生産指示の拒否、作り直しの不可 | `eighty-six` | `orderId`、`lineItemId`、`item` |
| `orders-in` | `request-production-order` | 注文ごとに1件にする |

- `madeBy` は `qdca10` または `qdca10pro` で始めます。Flink はこの値で機種の系列を判定します。
- 生産指示の元を「注文」ではなく `orders-in` にするのは、「注文」が明細ごとに1イベントで、注文ごとにまとめる処理が要るためです【仮】。
- 工程名と配送完了の表示は、「注文追跡」を `web-updates` に変換して追加します。

### お客様の名前の扱い

現状では、画面で入力した名前が `loyaltyMemberId` としてそのまま「注文」に公開されます。「注文データに個人情報を含めません」と合いません。

| 案 | 内容 | 影響 |
| --- | --- | --- |
| A（推奨） | Flink で `loyaltyMemberId` を、鍵を使った仮名の値に置き換えて公開する | Customer 360 は仮名で集計を続けられる。名前で履歴を引く画面は改修が要る |
| B | 「注文」から `loyaltyMemberId` を外す（null にする） | 顧客ごとの集計ができなくなる |
| C | 架空の名前だけを使う前提のまま、そのまま公開する | 改修は不要。要件の文を書き換える |

## 未決事項

| 決めること | 仮の案 |
| --- | --- |
| 指示の渡し方 | Kafka の指示用トピックと応答 |
| 「倉庫在庫」の追加 | 追加して9つにする |
| お客様の名前 | 案 A |
| 接続アダプターの生産指示の入力 | `orders-in` |
| 設備側の指示の形式 | 未定。実機と模擬信号の仕様を調べて決める |

## マージ先

| この文書の章 | `request.md` の位置 |
| --- | --- |
| 共通の決まり、指示、データプロダクト | 「ドメインとデータプロダクト」の表を拡張し、指示の節を追加 |
| データ契約 | 「データ契約に含める項目」を置き換え |
| 既成ドローンショップとの接続 | 「既成のドローンショップの利用」の後に追加 |
| 未決事項 | 「決める必要がある事項」の表に行を追加 |
