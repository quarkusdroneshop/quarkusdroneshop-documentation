# 工場クラスタ F への切り替え設計

2026-12-28 作成。設計案で、実装はしていません。前提の設計は [design.md](design.md) 2.4、5 章と [apps/factory.md](apps/factory.md) です。 ファサードと工場ごとの変換ルールは [facade-conversion.md](facade-conversion.md) です。
記述は、各リポジトリの `main` (`quarkusdroneshop-ansible` は `master`) のコードと定義を読んだ内容です。F クラスタはまだなく、切り替えは一度も試していません。
**【現状】** はコードで確認した今の動き、**【提案】** はこの文書の案、**【要検証】** は実機や環境で確かめる必要がある点です。

## 1. 目的と方針

今は、模擬工場 (`quarkusdroneshop-factory`) を B に置いています。本番では F クラスタ (工場) で動かします。

| 方針 | 意味 |
|---|---|
| F1. 工場の外との境界はトピックとスキーマだけ | 工場の場所が変わっても、A、B、C のアプリは変更も再起動もしない |
| F2. 動く工場は、常に 1 つ | 同じ指示を 2 か所で実行しない |
| F3. 切り戻せる | 切り替えの途中でも、B の模擬工場に戻せる |
| F4. 模擬と実機は、アプリの中の差し替え | クラスタの移動と、設備の差し替えは、別の日に行う |

F4 は重要です。**(1) 模擬工場のまま F に移す → (2) F で設備を実機に差し替える** の順にすると、問題の切り分けができます。

## 1.1 F は工場に置くエッジの OpenShift (2026-12-28 決定)

F はクラウドではなく、工場に置くエッジの OpenShift です。次の点が変わります。

| 項目 | 内容 |
|---|---|
| ノード数 | 1 台か 3 台かは未定。今のトピック定義は複製が 3 なので、ブローカーが 3 未満なら、複製の数と `min.insync.replicas` を F 用に変える **【要検証】** |
| 回線 | B と切れることを通常の状態として扱う。受けた指図は続け、結果は outbox と Kafka にためて、つながってから送る (4.1、4.3) |
| 起動 | B と切れたまま再起動すると、B のレジストリのスキーマを読めず、指示の読み込みと発行が止まる可能性がある。設備を止めない要件なら、F にスキーマの写しを置く案を検討する **【要検証】** |
| 資源 | 置くのは Kafka、factory、DB、Skupper まで。データプロダクト、Keycloak は置かない |
| 運用 | 現地で再起動や停電がある前提で、DB とKafka の永続ボリュームを確保し、バックアップを回線の外にも持つ |

工場は 1 つに集約し、その中に製造ラインを 2 本 (QDCA10、QDCA10Pro) 持ちます (2026-12-28 決定)。ラインの扱いは [facade-conversion.md](facade-conversion.md) 4.8 です。この文書の「工場は常に 1 つ」は、移行中に B と F の両方が動かないようにする意味です。

## 2. 境界 (工場の契約)

| 向き | トピック | 種類 | 書く | 読む |
|---|---|---|---|---|
| B → F | `request-factory-job` | 指示 | qdca10、qdca10pro | factory |
| F → B | `response-factory-job` | 返事 | factory | qdca10、qdca10pro |
| F → B | `dataproduct-process-progress` | データプロダクト | factory | production-control、counter (A)、homeoffice (C)、納期遵守の Flink (B) |
| F → B | `dataproduct-equipment-status` | データプロダクト (compact) | factory | production-control |
| F → B | `dataproduct-warehouse-stock` | データプロダクト (compact) | factory | production-control |

トピック名は変えません。サイト間は MirrorMaker 2 (`IdentityReplicationPolicy`) で複製します。

## 3. 今のまま切り替えると起きる問題

重い順です。

| # | 問題 | 原因【現状】 | 影響 |
|---|---|---|---|
| P1 | **過去の指示をすべて実行し直す** | `mm2-b-to-factory` は読み始めの位置を指定していない (MirrorMaker 2 の既定は最初から)。F の factory は `auto.offset.reset=earliest` で、指図の記録 (H2) は空 | 実機なら、過去の注文を作り直す |
| P2 | **工場が 2 つ同時に動く** | `droneshop.sh` は F があると factory を B の対象から外すだけで、B の Deployment は残る | 同じ指示を B と F の両方が実行する |
| P3 | **スキーマの ID が合わなくなる** | レジストリはクラスタごとに別。利用側は 1 つの URL を読む。C の homeoffice と B の Flink は B のレジストリを読む作り | F が書いたメッセージを読めない、または別のスキーマで読む。B に残る古いメッセージと、compact のトピックでは新旧が混ざる |
| P4 | 処理中の指図が消える | 指図と未送信のメッセージは、B の PVC の H2 にある | 切り替え中の注文が、完了しないまま残る |
| P5 | システム画面が F を見ない | `pod-monitor-setup.sh` は A、B、C だけ。F の接続先がないと、バックエンドは B を表示する。`CLUSTER_DOMAIN_F` も自動では入らない | 正常かどうかを誤る |
| P6 | 初期化とバックアップが F を含まない | `data-reset.sh` は factory を B の対象に固定。`backup-for-rebuild.sh` は A、B、C、DH だけ | 初期化が失敗するか、F のデータが残る。F は保存されない |
| P7 | 模擬と実物を区別できない | `simulated` は「観客の模擬ライン」かどうかで、模擬工場の「実機側のライン」は `false` | 切り替え前の模擬のデータが、本番の実績に混ざる |
| P8 | 設備を差し替えられない | `FactoryEngine` が `SimulatedDriver` を直接使う。ステーションの一覧もコードに固定 | README の「差し替えると実機につながる」は、今のままでは成り立たない |

## 4. 目標の構成【提案】

```
 B (バックオフィス)                                   F (工場)
 qdca10 / pro ── request-factory-job ──(MM2)──▶ request-factory-job ──▶ factory ──▶ 設備
 qdca10 / pro ◀─ response-factory-job ◀─(MM2)── response-factory-job ◀──┘
 production-control ◀─ dataproduct-* ◀─(MM2)── dataproduct-*
 Apicurio (工場の契約の正) ◀──────────── スキーマの読み取り ─────────────┘
```

### 4.1 スキーマの正は、B のレジストリに固定する (P3)

工場の契約 5 件のスキーマは、工場がどこにあっても **B の Apicurio** に登録し、F の factory もそこを参照します。

| 案 | 内容 | 評価 |
|---|---|---|
| **A (採用案)** | F の factory の書き込みと読み込みの両方で、B のレジストリを指定する | 利用側の設定も、過去のメッセージも変わらない。切り替えと切り戻しで、何もしなくてよい |
| B | F のレジストリに、B の ID を保ったまま取り込む | スキーマを変えるたびに、2 か所の ID をそろえる必要がある |
| C | 利用側を F のレジストリに向ける (`FACTORY_REGISTRY_URL`) | B に残る古いメッセージを読めなくなる。homeoffice と Flink の改修が要る |

- factory は、指示を読むためにすでに B のレジストリを使っています (`BACKOFFICE_REGISTRY_URL`)。依存は増えません。
- B と切れている間は、キャッシュがあれば発行を続けます。起動直後で切れている場合は送れませんが、outbox に残り、つながってから送ります。**【要検証】** キャッシュの期限が切れたときの動き。
- factory の変更: 送信の `apicurio.registry.url` を `FACTORY_CONTRACT_REGISTRY_URL` (未指定なら今の値) にする。
- 利用側の `FACTORY_REGISTRY_URL` は、B を指したままにします。`droneshop.sh` の「工場の URL を `FACTORY_SITE` から取る」処理は、B 固定に変えます。
- F の Apicurio は、当面使いません。
- 今の `factory-demo.sh prepare` は、`FACTORY_SITE=F` のとき、工場の 4 件のスキーマを B に登録しません【現状】。B への登録を、工場の場所にかかわらず行うように変えます (`request-factory-job` は、今も B に登録します)。

### 4.2 工場は常に 1 つにする (P2)

| 対策 | 内容 |
|---|---|
| 受信のスイッチ | factory に `FACTORY_ENABLED` を足し、`false` なら指示を受けず、定期の発行もしない。F を先に配備して、待機させられる |
| 名札 | `FACTORY_ID` (`sim-b`、`sim-f`、`line-1`) を、発行するメッセージのヘッダーに付ける |
| 自動配備の除外 | `FACTORY_SITE=F` のとき、B に factory が動いていたら、`droneshop.sh` は止まって知らせる (自動では消さない) |

### 4.3 過去の指示を実行しない (P1)

2 重に防ぎます。

1. `mm2-b-to-factory` に `consumer.auto.offset.reset: latest` を指定する。**【要検証】** MirrorMaker 2 がこの指定で最新から始めること。指定は最初の起動にだけ効くので、作り直すときはオフセットのトピックも確認する。
2. 指示に発行時刻 `issuedAt` (省略可) を足し、factory は `FACTORY_JOB_MAX_AGE` (案: 10 分) より古い指示を実行せず、`REJECTED` (理由 `EXPIRED`) を返す。回線が長く切れた後の一括実行も防げます。

### 4.4 指図の引き継ぎ (P4)

H2 は移さず、**空にしてから切り替える** (ドレイン) 方式にします。模擬の工程は 1 件が数十秒なので、待つ方が確実です。実機に切り替えた後は、指図の記録を引き継げるように、PostgreSQL にします (6 章)。

### 4.5 模擬と実物を分ける (P7)

`simulated` の意味は変えません (観客の模擬ライン)。`FACTORY_ID` が `sim-` で始まるものを模擬工場のデータとします。本番の実績は、切り替えの時刻より後で、`sim-` でないものだけを数えます。本番の開始前に、模擬のデータは初期化します。

## 5. 切り替えの手順【提案】

止める時間は、ドレインと確認を含めて 15〜30 分を見込みます (推定で、未計測)。注文の受け付けは止めません。指示は Kafka に残り、再開後に流れます。

### 5.1 事前 (利用に影響なし)

| # | 作業 | 完了の確認 |
|---|---|---|
| 1 | F クラスタを作り、`clusters.env` に `SITE_F_API` を足す | `droneshop.sh up --dry-run` に F の段階が出る |
| 2 | `factory-platform`、`gitops-setup`、`cicd` (F) | Kafka が Ready、トピックがある |
| 3 | F の factory を `FACTORY_ENABLED=false` で配備する | Pod が Ready。指示を読んでいない |
| 4 | Skupper の接続 (F ↔ B)、F から B のレジストリに届くこと | F の Pod から B のレジストリが 200 |
| 5 | F → B の複製 (`mm2-factory-to-b`) を作る | KafkaMirrorMaker2 が Ready |
| 6 | システム画面の権限とドメインに F を足す | システム画面で F の factory が正常 |
| 7 | バックアップを取る | `.complete` がある |

> **`droneshop.sh up` を一括で実行しないでください。** 今の手順は、`SITE_F_API` を足すと `factory-link` で B → F の複製まで作ります【現状】。事前の準備の間に、過去の指示が F へ流れます。実装の順 3、5 が済むまでは、段階を選んで実行します。

### 5.2 切り替え

| # | 作業 | 確認 | 戻し方 |
|---|---|---|---|
| 1 | B の qdca10、qdca10pro を 0 台にする (指示の発行を止める。指示は `request-work-order` に残る) | 2 つが 0 台 | 1 台に戻す |
| 2 | B の factory の指図が終わるのを待つ | `GET /sim/state` に処理中がない。outbox の未送信がない | 1 を戻す |
| 3 | B の factory を 0 台にする | 0 台 | 1 台に戻す |
| 4 | B → F の複製 (`mm2-b-to-factory`、最新から) を作る | Ready。F の `request-factory-job` が空 | 複製を消す |
| 5 | F の factory を `FACTORY_ENABLED=true` にする | 起動時の在庫と設備の状態が、B に届く | `false` に戻す |
| 6 | B の qdca10、qdca10pro を 1 台に戻す | 保留した指示が F で実行される | 1 から |
| 7 | 注文を 1 件通す | 注文ボードが 受付 → 完了 まで進む。納期遵守に出る | 7 章 |
| 8 | B の factory の Argo CD Application と PVC を片付ける (数日後) | ー | ー |

- 手順 1 の間、production-control が「指示に応答がない」を判断待ちに出すことがあります。取消や再送は、切り替えが終わるまで押さないでください。
- 在庫の棚の構成 (A1〜C3) を変える場合は、compact のトピックに古い棚が残るので、削除の印 (tombstone) を送ります。

### 5.3 切り戻し

手順 1、2 と同じように F を空にしてから、F の factory を止め、`mm2-b-to-factory` を消し、B の factory を戻します。B の factory は、残っている古い指示を読まないように、コンシューマーグループの位置を最新に進めてから起動します。**【要検証】**

## 6. 実機に向けたアプリの再設計 (P8)【提案】

クラスタの切り替えとは別の段階です。

| 項目 | 今 | 変更 |
|---|---|---|
| ドライバーの選択 | `SimulatedDriver` を直接使う | `EquipmentDriver` を注入し、`FACTORY_DRIVER=simulated\|fischertechnik` で選ぶ |
| 指示の実行 | DB のトランザクションの中で `start()` | 指図を `PENDING` で確定してから、外で設備に送る。取り消せない操作を、トランザクションに入れない |
| 二重実行の防止 | `workOrderId` を DB で確認 | 設備にも同じ番号を渡し、再送しても 1 回にする。応答がないときは、状態を問い合わせてから再送する |
| 設備の出来事 | 0.5 秒ごとに `events(now)` を取る | 取る方式は残し、実機のドライバーは受けた通知をためて返す。順序と重複は `eventId` で扱う |
| 工程とステーション | コードに固定 (`HBW`、`VGR`、`MPO`、`SLD`) | ルールのファイルに持つ |
| 管理 API | `/sim` (初期化、故障の予約) | 模擬のドライバーのときだけ有効にする |
| 障害からの復帰 | ステーションが `ERROR` | 担当者が確認して再開する操作を足す。自動で作り直さない |
| DB | H2 のファイル、レプリカ 1 | PostgreSQL。バックアップの対象にする |
| 安全 | ー | 非常停止と安全の制御は設備の側で持ち、アプリに頼らない |

設備の通信仕様は未調査です。仕様がわかるまで、`FischertechnikDriver` の中身は決めません。

## 7. 受け入れの確認

| # | 確認 | 合格 |
|---|---|---|
| T1 | 切り替え後、過去の指示が実行されない | F の指図は、切り替え後の注文だけ |
| T2 | 二重実行がない | 同じ `workOrderId` の `STARTED` は、工程ごとに 1 回 |
| T3 | 利用側がそのまま読める | production-control、counter、homeoffice、Flink の DLQ とエラーが増えない |
| T4 | 回線断 | B ↔ F を 5 分切っても、つないだ後に指図と進捗がそろう |
| T5 | 古い指示 | 期限を過ぎた指示は `EXPIRED` で返る |
| T6 | 切り戻し | B の模擬工場で注文が完了する |

T1〜T4 は、F がなくても、手元の Kafka 2 つと MirrorMaker 2 で先に確かめられます。

## 8. 実装の順番

| 順 | 内容 | リポジトリ | F がなくてもできる |
|---|---|---|---|
| 1 | スキーマの参照先の指定 (4.1) | factory、ansible | ○ |
| 2 | `FACTORY_ENABLED`、`FACTORY_ID`、指示の期限 (4.2、4.3) | factory、qdca10、qdca10pro | ○ |
| 3 | 複製の読み始めの位置、B に工場が残るときの停止 | ansible | ○ |
| 4 | システム画面、ドメイン、初期化、バックアップの F 対応 | ansible、homeoffice | ○ (動作の確認は F が要る) |
| 5 | 切り替えの手順をスクリプトにする (各段階で確認して止まる。既定は試行) | ansible | ○ |
| 6 | ドライバーの差し替えと DB (6 章) | factory | ○ |
| 7 | F の作成と切り替え | ー | × |
| 8 | 実機のドライバー | factory | × |

## 9. 決めてほしいこと

| # | 質問 | この文書の仮定 |
|---|---|---|
| Q1 | エッジの OpenShift のノードは 1 台か 3 台か | 3 台 |
| Q2 | 本番で、B と切れた工場は、どのくらい動き続ける必要があるか | 受けた指図だけを続ける。新しい指示は待つ |
| Q3 | 指示の期限は何分か | 10 分 |
| Q4 | 切り替えで注文の処理が 15〜30 分止まってよいか | よい |
| Q5 | 本番の開始時に、模擬のデータを消してよいか | 消す |
| Q6 | 実機の通信方式 (MQTT、OPC UA など) | 未定 |

## 10. IF 項目と、模擬・実機の切り替え

[quarkusdroneshop-documentation の factory-interface.md](../factory-interface.md) にまとめています。工場がない場合は、今の factory のダミーデータで動かします。
