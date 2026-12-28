# factory 設計（quarkusdroneshop-factory、模擬工場）

> **構成の変更 (2026-12-25):** 指示の形式の変換は qdca10 / qdca10pro (ファサード) に移し、factory は設備の形式の指示を受けます。詳しくは [設計書 2.4](../design.md#24-qdca10--qdca10pro-をファサードにする-2026-12-25)。以下は変更前の設計です。

製造ドメインのサービスです。当初別アプリにしていた work-order-converter と factory-gateway を1つにします（2026-12-24 決定）。模擬にするのは設備だけです。

**実装の状況 (2026-12-25):** 模擬ドライバーまで実装済みです。`FischertechnikDriver` はありません。

## 入出力

| 向き | トピック |
| --- | --- |
| 入 | `request-work-order`（指示） |
| 出 | `response-work-order`、`request-work-order-quarantine` |
| 出 | `dataproduct-process-progress`、`dataproduct-equipment-status`、`dataproduct-warehouse-stock` |

製造指示はデータプロダクトにせず、指示のままにします。受付と拒否の応答、再送が要るためです。

## モジュール

```
order       指示の受付、二重実行の防止、応答、隔離
converter   共通形式 ⇄ 設備の形式（版のある rules/*.yaml）
equipment   EquipmentDriver: start(job) / events / stock() / reset()
              ├ SimulatedDriver        段階1
              └ FischertechnikDriver   段階3（通信仕様は未調査）
publish     共通形式のイベントと outbox（切断中も保存し、あとで順に送る）
```

`converter` と `equipment` の間は、設備の形式だけを受け渡します。場面5と実機への差し替えは、この境界で行います。

## 変換

設備の形式【提案】:

```json
{ "job": "WO-000123", "slot_color": "W", "try": 1, "mpo_ms": 12000, "prio": 0, "virtual": false }
```

ルールには、項目の対応、値の変換（`WHITE`→`W`、秒→ミリ秒、基本の加工時間の加算）、値の範囲を書きます。承認済みの版だけを読み込み、1つ前に戻せます（A-09）。必須項目の欠落や範囲外は、推測で埋めず、隔離して拒否を返します（E-05、A-08）。
`orderId` と `lineItemId` は設備に渡さず、指図の表から進捗に付けます。

## 模擬ドライバー

設定と生成方法は [../design.md](../design.md) の 5.3 のとおりです。

- 指図は到着順に処理し、`prio` が高いものを先にします。実行中の指図は中断しません。
- 各ステーションは同時に1件です。
- 出庫では、指図の色の棚を番号の小さい順に選び、空にして公開します。該当がなければ出庫の失敗にします。
- `virtual=true` の指図は、実機側の棚とステーションを使わない別の模擬ラインで処理し、進捗に `simulated=true` を付けます。模擬ラインには在庫の制限を設けていません。
- 再起動後は残り時間から続けます。

## データ

受付の `jobs(work_order_id PK, order_id, line_item_id, result, reason, rule_version)`、模擬設備の `sim_job`、`sim_slot`、`sim_station`、`sim_fault`、送信予定の `outbox`。組み込み DB（H2 のファイル、永続ボリューム）。同じ `workOrderId` は実行せず、同じ応答を返します（E-06）。

## 管理 API

`GET /sim/state`、`POST /sim/reset`、`POST /sim/faults`（次の1件の色違い、工程の失敗）。`X-Admin-Token` ヘッダーで認証し（N-16）、トークンが未設定のときはすべて拒否します。Route は作りません。段階2の demo-console が呼びます。

## テスト

ルールごとの入力と期待する出力、範囲外と欠落の拒否、二重受信、4工程の順序と時刻（時計を差し替える）、在庫と棚の順、色違いと失敗の注入、切断後に欠落なく順に送ること、再起動後に二重実行がないこと、初期化。
