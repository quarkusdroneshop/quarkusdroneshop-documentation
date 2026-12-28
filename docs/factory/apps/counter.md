# counter 設計（quarkusdroneshop-counter の改修）

受注ドメインの注文の正本です。当初別アプリにしていた order-adapter（生産管理との接続）と order-tracking（注文追跡）の役割を持ちます（2026-12-24 決定）。

**実装の状況 (2026-12-25):** 実装済みで、2026-12-26 の時点で `main` にマージ済みです。

## 入出力

| 向き | トピック | 区分 |
| --- | --- | --- |
| 入 | `orders-in`、`dataproduct-order-events` | 既存 |
| 入 | `response-production-order`、`dataproduct-production-plan`、`dataproduct-process-progress`、`dataproduct-production-result` | 追加 |
| 出 | `web-updates` | 既存（項目を追加） |
| 出 | `request-production-order`、`orders-up`、`eighty-six`、`dataproduct-order-tracking` | 追加 |

`orders-up` と `eighty-six` は、order-events（Flink）の入力として出し続けます。

## 切り替え

工場連携は設定 `droneshop.factory.enabled`（既定 false）で有効にします。無効なら今と同じ動きで、既成デモは壊れません。有効にするのは、qdca10 / qdca10pro を止めた後です。

## パッケージ

| パッケージ | 役割 |
| --- | --- |
| `counter.domain.factory` | 追跡の表と、状態の規則 |
| `infrastructure.factory` | 受信、outbox の送信、再送と配送完了、API |

## 処理

1. **明細の特定（既存の不具合の修正）:** 完了の通知は `lineItemId` で明細を特定し、完了か取消が済んだ明細は変えません。工場連携の有無に関係なく直します。
2. **生産指示:** 注文を保存するトランザクションで、指示を outbox に積みます。注文ごとに1件です。応答がなく 60 秒経てば、同じ内容で再送します。
3. **拒否:** 対象の明細を取消にし、`eighty-six` を出します。
4. **実績:** `goodQty=1` なら明細を完了にし、`orders-up` を出します。`goodQty=0` で `reworkPlanned=false` なら取消にし、`eighty-six` を出します。作り直し予定なら、追跡の状態だけを変えます。
   - 明細は Flink を経由せず直接更新するので、画面は Flink のチェックポイントを待ちません。あとで届く order-events の完了は、同じ明細なので何も起きません。
5. 指示は注文の保存と同じトランザクションで積むので、応答が注文より先に届くことはありません。追跡していない注文のイベントは無視します。
6. `madeBy` は `qdca10-factory` / `qdca10pro-factory` です。

## 注文追跡

- 明細: 受付 → 計画済 → 製造中 ⇄ 作り直し → 製造完了、または取消。古い `attempt` のイベントは無視し、状態は前にだけ進めます。
- 注文: 配送完了 > 出荷完了 > 取消 > 製造中 > 納期確定 > 受付 の順に判定します（request.md の表）。ただし、一部が完了して残りが計画済の場合は、表のままだと「受付」に戻るので、「製造中」にします。既存の `OrderStatus` は変えず、追跡の表に別に持ちます。
- 出荷完了の時刻を保存し、定期実行で 10 秒を過ぎた注文を配送完了にします。
- 状態が変わるたびに、`dataproduct-order-tracking` と `web-updates` を出します。`web-updates` を書くのは counter だけです。
- `web-updates` には `stage`、`process?`、`dueAt?`、`simulated` を足します。

## API

- `GET /api/orders/{orderId}`: 現在の状態。
- `GET /api/orders/{orderId}/timeline`: 出来事を発生時刻順に返します（F-18【提案】）。

web からの呼び出しに限定し、外部の Route には出しません。

## データ

追加する表: `factory_order`、`factory_line`、`factory_event`（`event_id` が主キー。時系列の元と重複排除を兼ねる）、`factory_outbox`。
本番は Hibernate のスキーマ自動管理がオフなので、`src/main/resources/db/factory-integration.sql` を流します。

## テスト

既存のテスト、明細の特定と二重の完了通知、工場連携の無効時に今と同じ動きになること、拒否と作り直し、順不同と重複を混ぜた状態遷移、配送完了のタイマー（再起動を含む）、`orders-up` の形が Flink の表定義と一致すること。
