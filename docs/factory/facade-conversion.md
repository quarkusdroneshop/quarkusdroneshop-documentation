# 2 本の製造ラインと、ファサードの変換ルール (詳細設計)

2026-12-28 作成。前提は [design.md](design.md) 2.4、[factory-f-cutover.md](factory-f-cutover.md) です。
**【現状】** は `quarkusdroneshop-qdca10`、`-qdca10pro`、`-factory`、`-production-control` の `main` のコードを読んだ内容、**【提案】** は未実装の設計です。

## 0. 前提 (2026-12-28 決定)

- **工場は 1 つ**に集約します。複数の工場への振り分けは作りません。
- **製造ラインは 2 本**です。QDCA10 (Pro 以外) と QDCA10Pro です。

今の実装は「設備は 1 組」が前提です【現状】。生産管理の `Planner` は工程ごとに同時 1 件で計画し、模擬工場のステーションも 1 組です。ラインを 2 本にする改修は 4.8 です。

## 1. 役割

生産管理は、設備に依存しない形の製造指示を出します。ファサードは、担当ラインの設備の形に変えます。ラインの設備が変わっても、生産管理、受注、本部のアプリは変えません。

```
production-control ── request-work-order ──▶ qdca10      (Pro 以外) ──┐
                                             qdca10pro   (Pro)      ──┤ request-factory-job ──▶ factory ──▶ 設備
production-control ◀─ response-work-order ── qdca10 / qdca10pro ◀─────┘ ◀── response-factory-job ──┘
```

変換の場所は 2 つあります。

| 場所 | 向き | 持ち主 | 例 |
|---|---|---|---|
| ファサード (B) | 共通の指示 → ラインの指示、ラインの返事 → 共通の返事 | 製造ライン (qdca10 / qdca10pro) | 色 `WHITE` → `W`、追加秒 → 加工時間 |
| factory のドライバー (F) | 設備の信号 → 共通の進捗・状態・在庫 | 工場 | `HBW` → `RETRIEVE` |

## 2. ファサードの動き【現状】

| 項目 | 動き |
|---|---|
| 担当の分け方 | 指示の `model` に `_Pro` を含めば qdca10pro、含まなければ qdca10。両方が同じトピックを別のグループで読み、担当でないものは捨てる |
| 受け付ける機種 | qdca10 は `QDC_A10` で始まるもの、qdca10pro は `QDC_A105_Pro` で始まるもの。それ以外は拒否 |
| 状態 | 持たない。同じ指示が 2 回届けば 2 回渡し、factory が `job` で 1 回にする |
| 受信の確定 | 次のトピックに送れたことを確かめてから (待ち時間 10 秒) |
| 有効化 | `DRONESHOP_FACADE_ENABLED=true`。無効なら模擬の製造 |

### 2.1 項目の変換 (`rules/work-order-v1.yaml`)【現状】

| 共通 (`request-work-order`) | 工場 (`request-factory-job`) | 変換 | 拒否の条件 |
|---|---|---|---|
| `workOrderId` | `job` | そのまま | 空 (DLQ) |
| `orderId`、`lineItemId`、`model` | 同じ名前 | そのまま | 空 (DLQ) |
| `color` | `slot_color` | `WHITE`→`W`、`RED`→`R` | ほかの値は `RANGE` |
| `attempt` | `try` | 1〜10 | 範囲外は `RANGE` |
| `extraSeconds` | `mpo_ms` | ×1000 + 8000 | 8000〜600000 の外は `RANGE` |
| `deliveryOption` | `prio` | `NORMAL`→0、`EXPRESS`→1 | ほかの値は `RANGE` |
| `simulated` | `virtual` | そのまま | 空は `FORMAT` |
| `eventId` | `eventId` | `job|<workOrderId>|<attempt>` の SHA-256 | ー |

`planVersion` は工場へ渡しません。

### 2.2 失敗の扱い【現状】

| 失敗 | 行き先 | 生産管理への返事 |
|---|---|---|
| ルールに合わない値 | `request-work-order-quarantine` (理由、詳細、ルールの版、元の指示) | `REJECTED` |
| `workOrderId` などがない、形式が読めない | `request-work-order.dlq` | なし |
| 工場の返事が読めない | `response-factory-job.dlq` | なし |

返事は `job` を `workOrderId` に戻すだけで、`result` と `reason` は工場の値がそのまま出ます。

## 3. 今の形でラインの設備を替えるときの限界

| # | 限界 | 影響 |
|---|---|---|
| L1 | ルールがアプリのイメージに入っている | 直すたびに、ビルドと配備が要る |
| L2 | 2 つのラインで同じルールのファイル | ラインごとに設備の形式が違うと、分けて持てない |
| L3 | 工場の指示の項目が、Avro のスキーマで固定 (`slot_color`、`mpo_ms` など) | 項目の違う設備には、ルールだけでは対応できず、コードとスキーマの変更になる |
| L4 | ルールで書けるのは、対応表と一次式だけ | 定数、単位の丸め、複数の項目の組み合わせができない |
| L5 | 返事の理由は変換しない | 工場独自の理由コードが、生産管理にそのまま届く |
| L6 | qdca10 と qdca10pro に、ほぼ同じコードがある | 直し忘れが起きる |
| L7 | 版を指示に残さない (拒否のときだけ) | どのルールで作った指示か、後から追えない |

## 4. 設計【提案】

### 4.1 ルールはラインごとに持つ

| 軸 | 指定 | 値 | 決めるもの |
|---|---|---|---|
| ライン | アプリ (qdca10 / qdca10pro) | `qdca10`、`qdca10pro` | 担当する機種、変換のルール、出力の項目、理由の対応 |

ルールのファイルは `rules/<ライン>-v<版>.yaml` です。ConfigMap を `FACTORY_RULES_DIR` にマウントし、なければアプリに入っている版を使います (L1、L2)。模擬と実機で形式が違う間は、版で分けます。

### 4.2 工場の指示を、固定の枠とラインごとの項目に分ける (L3)

新しいトピック `request-factory-job-v2` にします。今のトピックは、切り替えが終わるまで残します。

| 項目 | 型 | 内容 |
|---|---|---|
| `eventId`、`job`、`orderId`、`lineItemId`、`model` | string | 今と同じ |
| `line` | string | `qdca10` か `qdca10pro`。factory はこの値で設備を選ぶ |
| `ruleVersion` | string | 変換に使った `<ライン>-v<版>` (L7) |
| `issuedAt` | timestamp-millis | 古い指示を実行しないため ([切り替え設計](factory-f-cutover.md) 4.3) |
| `attempt` | int | 共通の項目 |
| `virtual` | boolean | 共通の項目 |
| `params` | map (string / long / double / boolean) | ラインの設備ごとの項目 |

スキーマは 2 本のラインで 1 つになります。`params` の中身は型で守れないので、ルールの `output` で項目と型を宣言し、送る前に確かめます。

### 4.3 ルールの書き方 (L4、L5)

QDCA10 の模擬設備 (今と同じ結果になる定義):

```yaml
line: qdca10
version: 2
approved: true
approvedBy: "<承認者>"
accepts: ["QDC_A10*"]
output:                      # params の項目と型。ここにない項目は送らない
  slot_color: string
  mpo_ms: long
  prio: long
rules:
  slot_color: { from: color, values: { WHITE: W, RED: R } }
  mpo_ms:     { from: extraSeconds, factor: 1000, base: 8000, min: 8000, max: 600000 }
  prio:       { from: deliveryOption, values: { NORMAL: 0, EXPRESS: 1 } }
reply:
  results: { ACCEPTED: ACCEPTED, REJECTED: REJECTED }
  reasons: { FORMAT: FORMAT, RANGE: RANGE, EXPIRED: EXPIRED }
  unknownReason: EQUIPMENT
```

QDCA10Pro の設備の形式が違う場合の例 (**架空の形式**。実機の仕様は未調査):

```yaml
line: qdca10pro
version: 2
approved: true
accepts: ["QDC_A105_Pro*"]
output:
  recipe: string
  processSeconds: long
  urgent: boolean
rules:
  recipe:         { template: "{model}-{color}", lookup: recipes }   # 表にない組は RANGE
  processSeconds: { from: extraSeconds, base: 8, min: 8, max: 600 }
  urgent:         { from: deliveryOption, equals: EXPRESS }
tables:
  recipes: { "QDC_A105_Pro01-WHITE": R-101, "QDC_A105_Pro01-RED": R-102 }
reply:
  results: { OK: ACCEPTED, NG: REJECTED }
  reasons: { E01: RANGE, E02: EQUIPMENT }
  unknownReason: EQUIPMENT
```

使える変換は、次に限ります。任意の式は書けないようにします。

| 変換 | 意味 |
|---|---|
| `from` | 共通の項目をそのまま |
| `const` | 固定の値 |
| `values` | 対応表。ない値は拒否 |
| `factor`、`base`、`min`、`max`、`round` | 一次式と丸め。範囲外は拒否 |
| `template` + `lookup` | 複数の項目の組を、表で引く |
| `equals` | 一致すれば `true` |

共通の返事の理由は `FORMAT`、`RANGE`、`EXPIRED`、`EQUIPMENT`、`BUSY` に固定します。工場の元の理由は、ログと隔離のメッセージに残します。`production-control` は理由の値で処理を分けず、`REJECTED` なら判断待ちにして理由を表示します【現状】。理由が増えても改修は要りません。

### 4.4 起動時と実行時の検査

| 時点 | 検査 | 失敗したとき |
|---|---|---|
| 起動 | `approved: true`、`line` がアプリと一致、`output` の全項目にルールがある、表の参照がある | 起動しない (readiness が失敗し、古い Pod が動き続ける) |
| 変換 | 必須の項目、値の範囲、`output` の型 | 隔離して `REJECTED` |

### 4.5 版の切り替えと戻し方

1. 新しい版を Git に追加し、テストを通して、承認を記録する。
2. **比較実行:** `FACTORY_RULES_SHADOW_VERSION` を指定すると、本番の版で送りながら、新しい版の結果も作り、違いだけをログに出す。
3. `FACTORY_RULES_VERSION` を切り替えて再起動する。指示は Kafka に残るので失われません。
4. 戻すときは、版を前の値にする。

ファサードは状態を持たないので、切り替えの途中の指図に影響しません。返事の対応表は、古い版の指図の返事も読めるように、消さずに足します。

### 4.6 コードの共有 (L6)

| 案 | 内容 | 評価 |
|---|---|---|
| **A (採用案)** | 変換の部分 (`Facade`、ルールの読み込み、検査) を共通のライブラリにし、2 つのアプリは担当の設定だけを持つ | 今の配備と名前を変えずに済む |
| B | 1 つのイメージを `LINE` の指定で 2 回配備する | 単純だが、qdca10 / qdca10pro に残る模擬製造と分ける作業が大きい |

### 4.7 進捗・状態・在庫の変換は factory に置く

棚の在庫と共有の設備はラインに分けられないので、ファサードを通さず、factory が共通の形で発行します。対応表は `rules/device.yaml` に持ちます。

```yaml
process: { HBW: RETRIEVE, VGR: TRANSPORT, MPO: PROCESS, SLD: SORT }
phase:   { START: STARTED, END: COMPLETED, FAIL: FAILED }
color:   { W: WHITE, R: RED, B: BLUE }
```

### 4.8 ラインを 2 本にする改修

どの設備を共有するかは未確認です。ここでは **出庫の棚 (HBW) は共有し、搬送・加工・仕分けはラインごと** と仮定します。共有の範囲は、コードではなく設定で持ちます。

```yaml
stations:
  - { id: HBW,          step: RETRIEVE,  lines: [qdca10, qdca10pro] }   # 共有
  - { id: QDCA10-VGR,   step: TRANSPORT, lines: [qdca10] }
  - { id: QDCA10-MPO,   step: PROCESS,   lines: [qdca10] }
  - { id: QDCA10-SLD,   step: SORT,      lines: [qdca10] }
  - { id: QDCA10P-VGR,  step: TRANSPORT, lines: [qdca10pro] }
  - { id: QDCA10P-MPO,  step: PROCESS,   lines: [qdca10pro] }
  - { id: QDCA10P-SLD,  step: SORT,      lines: [qdca10pro] }
```

| アプリ | 今【現状】 | 変更 |
|---|---|---|
| factory | ステーション 1 組 (コードに固定) | 設定から読む。指示の `line` で設備を選ぶ。空き待ちはステーションごと |
| production-control の `Planner` | 工程ごとに同時 1 件 | 空き時刻をステーションごとに持つ。指図のラインは `model` で決める (ファサードと同じ規則) |
| 同、特急の割り込み | 全指図が 1 列 | 同じラインと共有の設備に影響する指図だけで判断する |
| 同、工程の所要時間 | `production.durations-ms` が 1 組 | ラインごとに指定する (未指定なら共通) |
| `dataproduct-equipment-status` | `equipmentId` はステーション名 | ライン付きの ID にする。項目の追加は不要。古い ID には削除の印 (tombstone) を送る |
| `dataproduct-process-progress` | ラインの項目がない | 省略可の `line` を足す (後方互換) |
| `dataproduct-warehouse-stock` | 棚 9 個 | 変えない (共有) |
| 画面 (生産管理の設備、本部のシステム) | 1 組を表示 | ラインごとに並べる |

- 片方のラインの設備が `ERROR` でも、もう片方は続けます。共有の棚が止まると、両方が止まります。
- 棚の在庫の引き当ては、今までどおり生産管理が 1 か所で持つので、2 本で取り合いになりません。
- `counter` の注文の明細は、すでに製造ライン (`assembly_line`) を持っています【現状】。

## 5. テスト

| 種類 | 内容 |
|---|---|
| 見本の比較 | `rules/cases/<ライン>/*.json` に、入力と期待する出力を置き、CI で全件を比べる。今の版は、今の実装と同じ結果になることを確かめる |
| 拒否 | 対応しない色、範囲外の追加秒、知らない機種で、隔離と `REJECTED` になる |
| 分担 | 全機種が、どちらか一方のファサードだけで処理される |
| 独立 | 片方のラインを止めても、もう片方の注文が完了する |
| 二重 | 同じ指示を 2 回送っても、指図は 1 件 |
| 契約 | `params` が `output` の宣言と一致する |

## 6. ラインの設備を替える手順

1. 設備の指示と返事の形式、理由コードを入手する。
2. そのラインのルールの新しい版と、見本を書く。
3. 設備と話すドライバーを factory に足す ([切り替え設計](factory-f-cutover.md) 6 章)。もう片方のラインは、今のドライバーのまま動かせるように、ドライバーはラインごとに選ぶ。
4. 比較実行と、模擬の相手を使った通し確認をする。
5. 承認を記録し、版を切り替える。

項目とスキーマの追加がなければ、ファサードのコードは変えません。

## 7. 移行の順番

| 順 | 内容 | 利用への影響 |
|---|---|---|
| 1 | 共通のライブラリ化と、今のルールの見本テスト | なし |
| 2 | ルールの外部化とラインごとの分割 | なし |
| 3 | `request-factory-job-v2` を factory が読めるようにする (両方を読む) | なし |
| 4 | ファサードの送り先を v2 にする | なし (同じ `job` で二重にならない) |
| 5 | factory のステーションを設定にして、2 本にする | 設備の画面の表示が変わる |
| 6 | 生産管理の計画をライン対応にする | 回答納期が短くなる |
| 7 | 古いトピックを削除する | なし |

順 5 と 6 は同じ日に切り替えます。片方だけだと、計画と実際の進み方がずれます。

## 8. 決めてほしいこと

| # | 質問 | この文書の仮定 |
|---|---|---|
| Q1 | 2 本のラインで共有する設備はどれか | 出庫の棚だけ共有 |
| Q2 | ラインの設備の形式は、同じか違うか | 違ってもよいように、ルールを分ける |
| Q3 | 片方のラインが止まったとき、もう片方で代わりに作るか | 作らない |
| Q4 | ルールを承認する人は誰か | 工場の担当者 |
| Q5 | 現場でビルドせずにルールを直したいか | 直したい (ConfigMap) |
