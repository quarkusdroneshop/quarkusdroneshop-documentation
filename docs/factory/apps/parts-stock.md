# パーツ在庫の設計

2026-12-24 作成。inventory、production-control、web は実装しました。homeoffice は 2026-12-25 に実装しました (画面も作り替え、[画面案](../mockup/homeoffice-design.html))。クラスタにはアプリを配備しました (2026-12-26 に稼働を確認。在庫の動きの通し確認は未実施)。**【提案】** はこの設計で置いた案です。

## 方針

機材の在庫と同じく、バックオフィスで管理します。パーツ在庫の正は quarkusdroneshop-inventory です。

| データ | 正を持つアプリ | 操作する画面 |
| --- | --- | --- |
| パーツの在庫数 | inventory | homeoffice の在庫管理 |
| 機材の在庫数 | inventory (変更なし) | 同上 |
| パーツの価格と対応関係 | production-control の部品カタログ | production-control の `/admin` |
| ワークの色ごとの棚の在庫 | factory (変更なし) | 工場 |

在庫を持つのはオプション部品だけです。`BASE`、`FEE`、外装色 `COLOR` は対象外です【提案】。明細1つは、選んだ部品を各1個使います。

## 流れ

1. inventory は、パーツ在庫を `dataproduct-parts-stock` に公開します。
2. web は、在庫が 0 の部品を「在庫切れ」と表示して、選べなくします。
3. production-control は、受付のときに部品を引き当てます。引き当て可能数 = 在庫数 − 消費が未反映の引き当て数。足りない明細は拒否します (E-01、E-02 と同じ扱い。在庫切れの部品名を返します)。
4. 良品で完了した指図の分を、production-control が `request-parts-consume` で inventory に送ります。
5. inventory は在庫を減らし、反映した指図番号を付けて公開します。production-control は、それを見て引き当てを解きます。
6. 明細の取消では、引き当てを解くだけで、在庫は減らしません。作り直しは同じ引き当てを使い、部品は1回だけ消費します【提案】。

## メッセージ

| トピック | 種類 | キー | 項目 |
| --- | --- | --- | --- |
| `dataproduct-parts-stock` | データプロダクト (所有: 在庫) | `partId` | `eventId`、`quantity`、`appliedWorkOrderIds` (直近100件)、`updatedAt` |
| `request-parts-consume` | 指示 | `workOrderId` | `eventId`、`orderId`、`lineItemId`、`workOrderId`、`partIds`、`occurredAt` |

- `eventId` は指図番号から決めます。inventory は処理済みの `eventId` を記録し、二重に減らしません。
- 反映した指図番号を在庫数と同じレコードに入れるのは、引き当ての解除と在庫の減少がずれて、二重に数えたり、数え漏らしたりしないためです。

## 対応表と残数 (実装済み)

production-control の `/admin/matrix` に、機材9機種と部品の対応を ○ (付けられる)、△ (ほかの部品しだい)、× (付けられない) で表示し、機材と部品の残数を並べます。残数は起動のたびに2つのトピックを先頭から読み、保存しません。

## アプリごとの変更

| アプリ | 変更 |
| --- | --- |
| (状況) | inventory、production-control、web、homeoffice は実装済み。counter は生産指示に `partIds` を追加済み |
| inventory | `parts_stock` 表 (初期値 999)、`GET /inventory/parts`、`POST /inventory/parts/restock`、消費の指示の受信、在庫の公開。今の `Item` (機材) とは別に持ちます |
| production-control | 在庫の取り込み、部品の引き当てと解除、消費の指示の送信。部品を追加したら、在庫は inventory で登録します |
| web | 在庫の取り込み、在庫切れの表示と注文時の検査 |
| homeoffice (backend、UI) | 在庫管理の画面にパーツの欄と補充を追加 |
| ansible | 2つのトピックと権限、サイト間の中継 |

実装の順番は、inventory、production-control、web、homeoffice です。

## 要確認

- **配置:** inventory は B サイトで動いています。`request-parts-consume` と `dataproduct-parts-stock` を、DC の production-control との間でどう中継するかを決める必要があります。
- **在庫の情報がないとき:** 部品の在庫がまだ届いていない場合は、受け付ける案です【提案】。止める場合は、初回の公開を配備の条件にします。
- **機材の在庫:** 受付の判定は、今も工場の棚の在庫だけです。inventory の機材在庫も判定に含めるかは、決まっていません。

## 在庫切れのときの扱い (2026-12-25 実装)

在庫が足りないパーツや機材があっても、注文は受け付けます。上の「流れ」の 2 と 3 にある「選べない」「拒否する」は、この扱いに置き換えます。

- production-control は、指図を「補充待ち」(`WAITING`) にして、引き当てをしません。在庫がそろったら、受付順で計画の末尾に入れます。
- 補充にかかる目安は秒で持ちます。パーツは `dataproduct-parts-stock` の `restockSeconds` (初期値 120、補充の API で変更)、機材は設定値 180 秒 (production-control と web の両方にあり、合わせる) です。
- web は、通常の納期の目安に一番長い補充の目安を足し、特急は選べなくします。
- 補充は自動ではありません。inventory で補充するまで、製造は始まりません。
- `request-production-order` の明細に `partIds` を追加しました。

## 今の制限

- 画面の残数は在庫数そのもので、引き当て済みの分は引いていません。
- 機材の在庫は、0 かどうかを見るだけで、引き当ても消費もしません。
- ワークの色ごとの棚の在庫が足りない場合は、今までどおり受け付けません。
- inventory の在庫は、再起動で初期値に戻ります (スキーマ生成が `drop-and-create`)。処理済みの指示の記録も消えるので、本番で使う前に変える必要があります。
