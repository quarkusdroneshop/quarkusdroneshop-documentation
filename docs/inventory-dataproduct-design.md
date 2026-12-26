# 設計案: homeoffice の在庫管理を、データプロダクト経由にする

状態: 2026-12-26 に、参照の置き換え (下の手順 1) を C に反映しました。反映の前後で、機体 9 件と部品 37 件の値が一致することを確認しています。補充の置き換えは、案の段階です。

## 変更前の形

homeoffice (C) の在庫管理の画面は、inventory (B) の REST API を直接呼びます。[原則の現状](principles-status.md) の原則1の違反です。

| 操作 | REST API |
|---|---|
| 部品の在庫の参照 | `GET /inventory/parts` |
| 部品の在庫の補充 | `POST /inventory/parts/restock` |
| 機体の在庫の参照 | `GET /inventory` |
| 機体の在庫の補充 | `POST /inventory/restock` |

## 案の形

参照は公開済みのデータプロダクトを読み、補充は依頼トピックに書きます。

```
C: homeoffice ── request-parts-restock / request-inventory-restock ──▶ (複製 C → B) ──▶ B: inventory
C: homeoffice ◀── shop-bsite.dataproduct-parts-stock / -component-stock-quantity ◀── (複製 B → C、設定済み)
```

### 参照 (新しいトピックは不要)

| 画面の項目 | 読むトピック (C) | キー |
|---|---|---|
| 部品の在庫数、補充の秒数 | `shop-bsite.dataproduct-parts-stock` | `partId` |
| 機体の在庫数 | `shop-bsite.dataproduct-component-stock-quantity` | `item` |

- 2 つとも C のクラスターにあることを確認しました (中身は未確認)。
- スキーマは B の Apicurio から取ります (`BSITE_APICURIO_REGISTRY_URL`。customer-360 で使っている設定)。
- homeoffice は起動のたびに先頭から読み、キーごとの最新の値をメモリーに持ちます (web の見積り画面と同じ方式)。両トピックは compact です。

### 補充 (新しいトピック 2 つ)

| トピック | キー | 項目 |
|---|---|---|
| `request-parts-restock` | `partId` | `eventId`, `partId`, `quantity` (0 以上), `restockSeconds` (任意), `requestedAt` |
| `request-inventory-restock` | `item` | `eventId`, `item`, `quantity` (0 以上), `requestedAt` |

- `quantity` は加算ではなく、置き換える値です (今の API と同じ)。
- inventory は、処理済みの `eventId` を無視します (部品の消費の指示と同じ方式)。
- 読めないメッセージは `<トピック名>.dlq` に送ります (`request-parts-consume` と同じ)。
- スキーマは B の Apicurio に登録します。アプリは自動登録しません。
- 返事のトピックは作りません。更新後の在庫がデータプロダクトに出ることを、結果とします。

## 画面の変化

| 今 | 案 |
|---|---|
| 補充すると、更新後の在庫数がすぐ返る | 「依頼を送りました」と表示し、在庫数が変わるまで数秒かかる |
| inventory が停止していると、エラーになる | 参照は最後の値を表示する。補充の依頼は、復帰後に処理される |
| 存在しない品目はエラーになる | 画面の一覧にある品目だけを選ぶ。それ以外は DLQ に入り、画面には出ない |

## 変更するもの

| リポジトリ | 変更 |
|---|---|
| `datamesh-dataproducts` | 依頼トピック 2 つのスキーマと検査 |
| `quarkusdroneshop-ansible` | トピックの定義、C → B の複製 (新規) |
| `quarkusdroneshop-inventory` | 依頼の受信 2 つ。REST API は B 内の管理用に残す |
| `quarkusdroneshop-homeoffice` | 読み取り 2 つと書き込み 2 つ。REST の呼び出しと `INVENTORY_API_URL` を削除 |
| `quarkusdroneshop-homeoffice-ui` | 補充後の表示 |
| `datamesh-console` | `products.json` の接続の宣言 |

## 進める順番

1. 参照だけを置き換える (homeoffice だけで済み、戻しやすい)。**反映済み**
2. 依頼トピックと C → B の複製を作り、inventory の受信を配備する。
3. homeoffice の補充を切り替え、REST の呼び出しを削除する。

## 先に確かめること

- C から B へ複製する経路がありません。B の MirrorMaker2 が C の Kafka の外部リスナーに接続できるかを確かめます。接続できない場合は、homeoffice が B の Kafka に直接書く案にします。
- 機体の在庫を 0 にしたとき、`component-stock-quantity` に反映されるかを確かめます。
