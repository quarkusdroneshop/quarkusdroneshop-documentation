# ドローン受注生産デモ 設計書（段階1中心、工場はモック）

2026-12-24 作成。要件の正は [request.md](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/request.md) です。この文書は設計案です。どこまで実装したかは、次の「実装の状況」にまとめます。
**【提案】** はこの設計で置いた案、**【要確認】** は末尾の一覧（Q番号）で判断が必要な点です。
既存アプリの記述は、手元の各リポジトリの `main`（`quarkusdroneshop-ansible` は `master`）を読んだ内容です。実クラスタは確認していません。

> **構成の変更 (2026-12-25):** 生産管理を B に移し、qdca10 / qdca10pro を工場の手前の**ファサード**として残します (実装済み。クラスタには未適用) ([2.4](#24-qdca10--qdca10pro-をファサードにする-2026-12-25))。下の「実装の状況」の表は、変更前の構成で作った内容です。

## 2026-12-26 の状況

下の表と 3.3 の「クラスタへの配備 (未実施)」は、2026-12-25 の記録です。その後、次のとおり配備しました (クラスタは読み取りで確認)。

- A で web と counter (工場連携を有効化)、B で production-control、模擬工場、ファサードの qdca10 / qdca10pro、inventory が稼働しています。
- counter の工場連携は `main` にマージ済みです。
- F クラスタは未作成です。
- 残件は、quarkusdroneshop-documentation の `docs/factory-demo.md` にまとめます。

## 実装の状況 (2026-12-25)

手元の環境だけで確認しています。クラスタへの配備と push はしていません。

| 対象 | 実装したもの | 未実装 |
| --- | --- | --- |
| counter | 生産指示、注文追跡、明細の特定の修正 (ブランチ `feature/factory-integration`、`main` に未マージ) | クラスタでの有効化 |
| factory | 指示の変換、模擬工場、データプロダクトの発行、管理 API | 実機のドライバー |
| production-control | 引き当て、受付順の計画、特急、製造指示、実績、納期見込み、部品カタログ、承認画面、対応表と残数の表示、パーツの引き当て、補充待ち、消費の指示、模擬の製造ライン (F-19) | なし |
| web | 見積り画面 `/configure` (機材、カラー、オプション、見積りと注文)、サーバー側の検査、在庫数と補充待ちの納期の表示、注文状況の工程・納期・配送完了の表示、回答納期の送信、見込みの「暫定」表示、観客ページ `/audience` と会場画面 `/audience/board` (F-19)、QR コードの画像 | なし |
| inventory | パーツ在庫、補充の API、消費の指示の受信、在庫の公開 | クラスタ向けの中継 |
| homeoffice | パーツの在庫の一覧と補充 (backend)、上部メニューへの画面の作り替え、在庫管理・ダッシュボード・注文ボード (UI) | システムと設定の画面の作り直し |
| datamesh-dataproducts | order-events の名前と会員番号の仮名化、回答納期などの項目の追加 (手元の Flink 1.19 で Kafka への正規化の部分を実行して確認。Iceberg への書き込みと、Apicurio 2.x は未確認) | データ契約、切り替え手順 |
| quarkusdroneshop-ansible | なし | 新しいアプリ、トピック、権限の配備 |

web の回答納期は、画面の納期に余裕 (`droneshop.configurator.promise-margin-seconds`、初期値 30 秒) を足した値です。見込みが `provisional-after-seconds` (初期値 45 秒) より古いと「暫定」、期限を過ぎると「確認中」と表示します。回線の切断そのものは検出していません。

観客の注文 (F-19) の実装は次のとおりです。QR コードはサーバーで SVG にします (`com.google.zxing:core`)。指す URL は `droneshop.audience.public-url` で、未設定なら会場画面を開いた URL から作ります (TLS を手前で終端する配置では設定が要ります)。受付は、進行者が会場画面でトークン (`droneshop.audience.admin-token`、未設定なら開けられない) を入れて開きます。開き直すと前の回の記録は消えます。注文は1端末1件で、用意した構成は「かんたん」「空撮」「プロ」の3つです。進み具合は画面が2秒ごとに取得します (当初の案の SSE は使っていません)。記録は web のメモリに持つので、レプリカは1が前提です。棚の数を超えた分は、生産管理が模擬の製造ラインに回します。公開の入口は、別の Route `web-audience` です (2026-12-25)。ホスト名が `web-audience` で始まるか、`droneshop.audience.public-host` と同じリクエストには、観客ページに要る6つのパスだけを返し、他は 404 にします。進行者は、従来の Route から会場画面を開きます。QR コードが観客向けの入口を指すように、ConfigMap の `AUDIENCE_PUBLIC_URL` を必ず設定します。進行者のトークンは Secret `web-audience` (`admin-token`) です。従来の Route は制限していないので、会場から隠すには別の対策 (接続元の制限など) が要ります。クラスタでは未確認です。N-14 (100人の同時利用) は測っていません。

手元の Kafka での確認は、次の2つです。

- 注文から配送完了まで (通常と特急)。
- パーツ在庫の補充と消費の指示が、対応表の残数に反映されること。在庫切れのまま注文し、補充後に製造が完了して在庫が1つ減ることも確認しました。

実装中に要件から変えた点は、次の2つです ([request.md の一覧](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/request.md#実装中に変更したこと))。

- パーツは区分ごとの必須選択ではなく、「機材 → カラー → オプション」の順で選びます。
- 接続アダプターと注文追跡は、別のアプリにせず counter に入れています。

## 1. 範囲

- 詳しく設計するのは段階1（注文から配送完了まで、模擬工場、受付順の計画、手書きの変換ルール、契約、QR コード注文）です。段階2、3は、作り直しを避けるための接点だけを決めます。
- **モックにするのは設備だけ**とします（2026-12-24 決定）。形式変換、設備接続、生産管理は本物を作り、設備接続の下の「設備ドライバー」を模擬にします。実機に替えるときは、ドライバーの差し替えで済みます。

## 2. 改修対象

### 2.1 既存アプリ

| リポジトリ | 対象 | 変更の大きさ | 段階 |
| --- | --- | --- | --- |
| `quarkusdroneshop-web` | 注文画面、観客ページ、納期と工程の表示、構成の検査 | 大 | 1 |
| `quarkusdroneshop-counter` | 生産管理との接続、注文追跡、明細の特定の修正（3.2）。仕様は「流用」だが改修する | 大 | 1 |
| `datamesh-dataproducts` | order-events の SQL とスキーマ、新しいデータプロダクトの定義と契約 | 中 | 1 |
| `quarkusdroneshop-ansible` | 新サービス、トピック、サイト間の複製の配備 | 中 | 1 |
| `quarkusdroneshop-qdca10`、`quarkusdroneshop-qdca10pro` | 工場の手前のファサード (2.4) | 大 | 1 |
| `datamesh-console` | 利用申請と承認、止めた変更と影響の表示 | 中 | 2 |
| `tekton-pipelines` または `datamesh-dataproducts/pipeline` | 公開前の検査（契約の項目の削除、改名） | 小 | 2 |
| `developerhub-skeleton` | データプロダクトのひな形（F-13） | 小 | 2 |

reward、customerui は対象外です。inventory と homeoffice は、パーツ在庫の管理のために追加で改修します ([apps/parts-stock.md](apps/parts-stock.md)、2026-12-24 追加、未実装)。

### 2.2 新しいアプリ

アプリごとにリポジトリを分けます（2026-12-24 決定）。共通の契約と各アプリの設計は [apps/00-common.md](apps/00-common.md) にあります。

| アプリ | 配置 | 役割 | 段階 |
| --- | --- | --- | --- |
| [production-control](apps/production-control.md) | B | 引き当て、計画、製造指示、納期見込み、実績、部品カタログ、承認画面 | 1 |
| [factory](apps/factory.md) | 工場 | 指示の検査と変換、二重実行の防止、模擬工場、工程進捗、設備状態、倉庫在庫 | 1 |
| demo-console | DC | 壊してみる、初期化、カウンター | 2 |
| delivery-analytics | DC | 納期遵守分析 | 2 |

**統合の決定（2026-12-24）**

- request.md の接続アダプター（order-adapter）と注文追跡（order-tracking）は、counter に入れます。注文の記録と状態を1か所で持つためです。「注文追跡」はデータプロダクトのまま、counter が公開します。
- request.md の形式変換と設備接続は、factory の中のモジュールにします。
- 製造指示はデータプロダクトにせず、指示（`request-work-order`）のままにします。
- request.md には「実装中の変更」として反映しました (2026-12-25)。元の表とシーケンス図は残しています。

### 2.3 トピックの区別 (2026-12-25)

| 種類 | 何のためか | 読む人 | 約束事 | 例 |
| --- | --- | --- | --- | --- |
| 業務のやり取り | アプリが処理を進める | 決まった相手のアプリ | 作る側と読む側の合意だけ | `orders-in`、`web-updates` |
| 指示と返事 (`request-` / `response-`) | 相手に依頼し、受けたかどうかを返す | 送る側と受ける側の2者 | スキーマの互換性。カタログの利用申請の対象にしない | `request-work-order`、`response-work-order` |
| データプロダクト (`dataproduct-`) | 他のドメインに事実を提供する | 利用を認められたドメイン | 持ち主、契約 (項目、品質、鮮度)、版の管理、個人情報の加工 | `dataproduct-order-events`、`dataproduct-order-tracking` |

- 判断の基準は、知らない利用者が読み始めても、壊さず守る約束があるかです。
- 例外として、counter は `dataproduct-order-events` を読んで注文を完了にします。データプロダクトが業務の処理にも使われています。
- 指示と返事の接頭辞は、`cmd-` から `request-` / `response-` に変えました。

### 2.4 qdca10 / qdca10pro をファサードにする (2026-12-25)

**状況:** 実装し、手元の Kafka とレジストリで、注文から完了まで (Pro と Pro 以外の機種) を確認しました。クラスタへの適用、サイト間の複製は未確認です。

#### 流れとサイト

```
counter (A) → production-control (B) → qdca10 / qdca10pro (B: ファサード) → factory (F)
```

応答と進捗は逆の順に戻ります。F ができるまでは、factory (模擬工場) を B に置きます。

| サイト | アプリ |
| --- | --- |
| A | web、counter |
| B | inventory、production-control、qdca10、qdca10pro |
| F | factory |

#### 役割の分担

| アプリ | 持つもの | 持たないもの |
| --- | --- | --- |
| production-control | 引き当て、計画、納期見込み、実績。工場に依存しない形式の製造指示 | 設備の形式 |
| qdca10 / qdca10pro | 担当機種の指示の受け取り、検査、設備の形式への変換、工場の応答を共通形式に戻すこと | 指示の状態 (DB を持たない) |
| factory | 二重実行の防止、設備の制御 (模擬)、工程進捗、設備状態、倉庫在庫の発行 | 指示の形式の変換 |

- 変換ルール (`work-order-v1.yaml` の `job`) と `Converter` の指示の変換は、factory からファサードへ移します。工場が替わるときは、ファサードのルールだけを直します。
- 進捗、設備状態、倉庫在庫は、factory が共通形式で直接発行します。設備全体の状態は機種で分けられないので、2つのファサードを通しません。そのため、設備の語を共通の語にする対応表 (`process`、`phase`、`color`) は factory に残します。【要確認】これも工場の外に出したい場合は、変換専用の受け口が要ります。
- ファサードは状態を持ちません。同じ指示が2回届いても、そのまま2回渡し、factory が `workOrderId` と `attempt` で1回にします。

#### トピック

| トピック | 書く | 読む | 備考 |
| --- | --- | --- | --- |
| `request-production-order` | counter (A) | production-control (B) | A から B へ複製 |
| `response-production-order` | production-control | counter (A) | B から A へ複製 |
| `request-work-order` | production-control (B) | qdca10、qdca10pro (B) | 項目 `model` (機種) を追加。複製しない |
| `request-factory-job` (新) | qdca10、qdca10pro | factory (F) | 設備の形式 (`job`、`slot_color`、`try`、`mpo_ms`、`prio`、`virtual`)。B から F へ複製 |
| `response-factory-job` (新) | factory | qdca10、qdca10pro | 受付か拒否。F から B へ複製 |
| `response-work-order` | qdca10、qdca10pro | production-control | 共通形式の応答。複製しない |

- 2つのファサードは別のコンシューマーグループで同じトピックを読み、`model` で自分の分だけを処理します。名前に `_Pro` を含む機種は qdca10pro、それ以外は qdca10 です。知らない機種は qdca10 が拒否の応答を返します。
- `response-factory-job` も両方が読むので、応答に `model` を含め、同じ規則で担当を決めます。
- 変換に失敗した指示は、ファサードが `request-work-order-quarantine` に送り、拒否の応答を返します。
- `request-parts-consume` は、書く側と読む側が同じ B になるので、複製をやめます。

#### サイト間の複製とスキーマ

| 向き | トピック |
| --- | --- |
| A → B | `request-production-order` |
| B → A | `response-production-order`、`dataproduct-production-plan`、`dataproduct-production-result`、`dataproduct-delivery-estimate`、`dataproduct-parts-catalog`、`dataproduct-parts-stock`、`dataproduct-component-stock-quantity`、`dataproduct-process-progress` |
| B → F | `request-factory-job` |
| F → B | `response-factory-job`、`dataproduct-process-progress`、`dataproduct-equipment-status`、`dataproduct-warehouse-stock` |

- F が B に置かれている間は、B と F の間の複製はありません。
- 複製したメッセージのスキーマ ID は、最初に書いたレジストリのものです。`dataproduct-process-progress` は F → B → A と2回複製されるので、A の counter は **F のレジストリ**を読みます (`FACTORY_REGISTRY_URL`)。A から F のレジストリに届く必要があります。
- 受ける側の参照先: production-control は A (`DC_REGISTRY_URL`) と F、ファサードは F (`response-factory-job`)、factory は B (`request-factory-job`)、counter と web は B (`BACKOFFICE_REGISTRY_URL`) と F です。

#### 変更が要るもの

| 対象 | 変更 |
| --- | --- |
| qdca10、qdca10pro | ファサードの追加。今の模擬製造は設定で切り替えて残し、工場連携を有効にしたら受信を止める。CI/CD と候補環境で工場の受信を止める |
| factory | 入力を `request-factory-job` に変え、指示の変換を外す。応答は `response-factory-job` |
| production-control | 製造指示に `model` を追加 (互換性のため、既定値つき)。B に配備。DB、Secret `production-db`、Keycloak の設定は B |
| counter、web | B が発行するトピックの参照先を B のレジストリにする |
| quarkusdroneshop-ansible | `APPS_A` / `APPS_B`、複製の定義、スキーマの登録先、`factory-demo.sh enable --site B` の qdca10 停止を「ファサードの有効化」に変更、`production-oidc.sh` の実行先を B にする |

#### 受け入れる制約

- A と B の接続が切れている間は、注文は製造に進みません (以前は生産管理が A にあり、B の接続に関係なく計画できました)。counter の指示は Kafka に残り、接続が戻ると流れます。
- ファサードは機種ごとに2つですが、工場の設備は1組です。順番の管理は、今までどおり production-control の計画が持ちます。

## 3. 既存アプリの変更内容

### 3.1 quarkusdroneshop-web

**現状で分かったこと**

- `POST /order` は、`orders-in` に JSON を送ります（チャンネル名は `orders-up` ですが、トピックは `orders-in` です）。
- 価格は画面の値をそのまま使います。サーバー側の検査は、明細が空かどうかだけです。
- 画面の「お名前」は、明細の `name`（公開時は `lineItem.name`）に入ります。`loyaltyMemberId` に入るのはリワードのメールアドレスで、リワード無効（既定）なら空です。**request.md の記述と違います**（3.3 の仮名化に影響します）。
- `/dashboard/stream` は、全注文の更新を全ブラウザに送ります。お名前も含まれます。
- `web-updates` の受信は固定のコンシューマグループです。レプリカは 1 なので今は問題ありませんが、2 以上にすると、一部の画面に更新が届きません（N-14 の対応で注意が要ります）。

**変更** (当初の案。実装した API は `/configure/catalog`、`/configure/quote`、`/configure/order` で、数量は3までです。観客ページと進捗の表示は未実装です)

| 項目 | 内容 |
| --- | --- |
| 部品カタログ、納期見込みの写し | 2つのトピックを Pod ごとのグループで先頭から読み、メモリに持つ。`GET /catalog`、`POST /quote`（構成 → 費用と納期） |
| 構成画面 | 固定の9品目の一覧を、系列 → パーツ選択に変える。条件はカタログの内容から画面を組み立てる |
| 注文の検査 | サーバーで組み合わせ、価格、カタログの版（E-10）、在庫（E-01、有効な納期見込み）、9明細までを検査する。価格はサーバーで計算し直す |
| `orders-in` の追加項目 | `promisedDueAt`、明細ごとの `partIds`、`deliveryOption`、`catalogVersion`、`extraSeconds`（いずれも省略可） |
| 期限切れの見込み | 期限内は通常表示、回線断の間は「暫定」、期限切れは「確認中」（N-10） |
| 進捗の表示 | `web-updates` に省略可の `stage`、`process`、`dueAt`、`simulated` を足す。画面は状態を前にだけ進める |
| 観客ページ | `GET /audience`（用意した3構成）、`POST /audience/order`、`GET /audience/stream?token=...`。自分の注文だけをサーバー側で絞る。ニックネームは自動。受付の開始と終了は、認証した進行者だけ |
| 公開ページの保護 | 1端末1件（署名した Cookie とサーバー側の記録）。QR コードはサーバーで画像にする（CSP が外部スクリプトを許さないため） |

`web-updates` を書くのは counter だけです。画面側は「状態の順位が上がるときだけ反映」とします。`status` は既存の3値を変えず、細かい段階は `stage` に入れます。

### 3.2 quarkusdroneshop-counter

詳細は [apps/counter.md](apps/counter.md) です。

| 項目 | 内容 |
| --- | --- |
| 明細の特定 | `OrderService.onOrderUpTx` は完了のとき `lineItemId` を見ず、**先頭の未完了の明細**を完了にする。順不同の完成や二重の通知で誤るので、`lineItemId` で特定する |
| 生産管理との接続 | 生産指示の送信と再送、応答と実績の処理、`orders-up` / `eighty-six` の発行 |
| 注文追跡 | `dataproduct-order-tracking` の公開、配送完了、時系列の API |
| 画面への通知 | `web-updates` を書くのは counter だけ |
| 切り替え | `droneshop.factory.enabled`（既定 false）。無効なら今と同じ動き |

注文全体の状態は、仕様と違います。counter は取消の明細が1つでもあると `CANCELLED`、仕様は残りが製造完了なら「出荷完了」です。既存の状態は変えず、追跡の表で仕様の状態を持ちます。

`orders-in` の追加項目は、Jackson の既定の設定なら無視される見込みです。テストで確認します。

Counter が止まると、注文の記録に加えて、生産指示と進捗表示も止まります。指示とイベントは Kafka に残り、復旧後に続きから処理します。

### 3.3 datamesh-dataproducts（order-events）

| 項目 | 内容 |
| --- | --- |
| スキーマ | `promisedDueAt`、`partIds`、`deliveryOption`、`catalogVersion` を、既定値 null で追加（BACKWARD 互換） |
| 仮名化 | **`lineItem.name` と `loyaltyMemberId` の両方**を、秘密の値を混ぜたハッシュにする。`orders-up` 由来の行も同じ扱い |
| Iceberg、Trino | 履歴と現在の表、ビューに列を追加 |
| qdca10 由来の固定値 | `eighty-six` 由来の行の `sourceDomain='qdca10'` 固定は、今回は変えない |

- **実装 (2026-12-25):** 仮名は `anon-` + SHA-256(秘密の値 + 元の値) の先頭16桁です。秘密の値は Secret `dataproducts-pseudonym` (キー `secret`) で、ArgoCD の Job と `ocpdeploy.sh` は、ないと投入を止めます。web の購入履歴は、同じ値を `droneshop.pseudonym-secret` に設定して引きます (web の Deployment は、同じ Secret を読む。Secret を作り直したら web を再起動する)。埋め込んだ秘密の値は、Flink の画面やログを見られる人には見えます。homeoffice の画面には仮名が出ます。
- **Iceberg と Trino の列 (2026-12-25):** 追加した。すでに表があるサイトは、ジョブを入れ替える**前**に `iceberg/orders-events-tables.sql` の `ALTER TABLE` を実行し、ビューを作り直す (列がないと、書き込みジョブが失敗する)。手元では実行していない。
- 画面の名前は counter の DB の値を使うので、仮名化しても表示は変わりません。`lineItem.name` を使う下流（customer-360、homeoffice など）への影響は、実装前に確認します。
- **assembly-order-work と reward の仮名化 (2026-12-25):** 振り分けと状態の公開の2つのジョブも仮名にした。会員番号は、大文字と小文字を区別しないよう小文字にしてから仮名にする。reward は仮名のままポイントを付け、web が照会と通知で入力値を仮名にする。これまでのポイントは引き継がれない。
- **秘密の値は全サイトで同じ:** `ocpdeploy.sh` は asite でだけ自動で作る。他のサイトには `PSEUDONYM_SECRET` で渡す。
- **残る実名:** `orders-in` などの生のトピックと、切り替え前に公開したトピックの古いレコード、Iceberg の過去の行。
- Flink SQL の変更は、セーブポイントから再開できない可能性があります。読み直すと Iceberg に重複が入るので、切り替え手順（重複の扱いの判断を含む）を先に決めます（Q10）。
- **鮮度の注意:** このジョブは exactly-once で、チェックポイントは 10 秒です。コミット済みのデータだけを読む利用側（`read_committed`）には最大 10 秒ほど遅れ、鮮度の目標 5 秒を満たしません。counter の実際の設定と遅延を測り、必要なら間隔を短くします。

**公開前の検査 (2026-12-25):**

- スキーマの項目の削除と改名は、品質ゲートで `blocked` にします (以前は、人が確認して Sync する `manual`)。新しい版を並行して公開します。
- `check_dataproducts.py --contracts` は、変更して公開するプロダクトについて、OpenMetadata の契約、所有者、品質条件を確かめます。そろっていない、または確認できないときは `blocked` です。Pipeline では、Secret `dataproducts-om-gate` (`url`, `token`) があるときだけ検査します。実際の OpenMetadata では未確認です。
- 残る差: `ocpdeploy.sh` の直接投入と ArgoCD の手動 Sync は、ゲートを通りません。比較元 (`BASE`) は、配備中の版にする必要があります (直前のコミットだと、差し止めた変更が、次の回では差分に出ません)。

**新しいデータプロダクトの契約 (2026-12-25):** `quarkusdroneshop-ansible/script/openmetadata-new-product-contracts.py` が、9件の取り込み用ファイル (ODCS 3.1.0) を各アプリの Avro から生成します。OpenMetadata への取り込みは未実施で、ODCS の形式の検査もしていません。所有チーム、利用条件は仮です。品質の条件は、OpenMetadata には文章で載せ、**発行側のアプリのテストで保証します** (production-control、factory、inventory、counter の結合テストが、発行した全メッセージを確かめる)。稼働中のデータは検査せず、OpenMetadata に検査結果は出ません。納期遵守分析と、注文以外の既存のプロダクトは対象外です。

**クラスタへの配備 (2026-12-25、未実施):** クラスタの役割は、A が DC (web、counter、production-control)、B がバックオフィス (inventory)、F が工場 (factory) です。**F クラスタが立ち上がるまでは、模擬工場 (factory) を B に置き、そのデータを工場のデータとします。** `clusters.env` に `SITE_F_API` を設定すると F に切り替わります。`droneshop.sh up` (Runner アプリを含む) が次の順で実行します。

| ステージ | 対象 | 内容 |
|---|---|---|
| `factory-platform` | F | Operator、Kafka、Apicurio (PostgreSQL、データプロダクト、Keycloak は置かない) |
| `factory-link` | F、A、B | F のときは Skupper の接続。サイト間の複製、他サイトのレジストリの URL |
| `cicd` | A、B、F | production-control は A、factory は B (または F) に配備 |
| `factory-prepare` | A、B、F | トピック、そのクラスタで発行するスキーマ、Secret、production-control の DB |

- 複製は `openshift/factory-demo/mm2-*.yaml` です。トピック名を変えず、一方向だけです (A→工場: `request-work-order`、工場→A: `response-work-order` と工場のデータプロダクト3件、A→B: `request-parts-consume`、B→A: パーツ在庫2件)。
- 複製したメッセージのスキーマ ID は発行元のレジストリのものなので、受ける側のチャンネルは発行元を読みます (`DC_REGISTRY_URL`、`FACTORY_REGISTRY_URL`、`BACKOFFICE_REGISTRY_URL`。未設定なら自分のレジストリ)。
- factory と production-control の CI/CD は他のアプリと同じ形です。テスト、静的検査、本番の Kafka と DB から切り離した候補環境 (`deploy/candidate`) の DAST を行い、品質ゲートを通ったら Pipeline が Argo CD を Sync します。通らないときは人がレポートを見て Sync します。E2E テストはまだないので、ゲートの E2E の項目は 0 件で通ります。
- 工場連携の有効化は手動です: `factory-demo.sh enable --site A --apply`、続けて `enable --site B --apply` (qdca10 / qdca10pro を止める)。
- shop-cluster の接続には認可がないため、トピックごとの権限は定義していません。
- production-control の担当者の画面には、Keycloak のクライアント、Secret `production-oidc`、Route が必要で、手作業です。
- order-events の仮名化の切り替えは、`datamesh-dataproducts/docs/runbook-order-events-pseudonym-release.md` です。
- 実クラスタでは一度も実行していません。特に、サイト間の複製、他サイトのレジストリの参照、F の土台は未確認です。

### 3.4 配備（quarkusdroneshop-ansible）

- production-control と factory のビルドと配備、`dataproduct-*` と `request-*` / `response-*` のトピックを追加します。
- qdca10 / qdca10pro は停止せず、ファサードとして動かします (2.4)。模擬製造の受信と、ファサードの受信は、設定でどちらか一方だけを有効にします。両方が有効だと完了通知が二重になります。
- 切り替えは、**ファサードを先、counter の工場連携の有効化を後**にします。戻せるように、構成は切り替え式にします。
- 既成デモの構成は残し、このデモ用の設定を分けます【提案、Q4】。

## 4. データの流れ

```mermaid
flowchart LR
  subgraph a[A / 受注]
    web -->|orders-in| counter
    web -->|orders-in| flink[Flink order-events]
    flink -->|order-events| counter
    counter -->|web-updates| web
  end
  subgraph b[B / 生産管理とバックオフィス]
    pc[production-control]
    q[qdca10 / qdca10pro]
    inventory
  end
  subgraph f[F / 工場]
    factory[factory と模擬設備]
  end
  counter -->|request-production-order| pc
  pc -->|response-production-order| counter
  pc -->|request-work-order| q
  q -->|response-work-order| pc
  q -->|request-factory-job| factory
  factory -->|response-factory-job| q
  factory -->|process-progress / equipment-status / warehouse-stock| pc
  factory -->|process-progress| counter
  pc -->|delivery-estimate / parts-catalog| web
  pc -->|production-plan / result| counter
  pc -->|request-parts-consume| inventory
  inventory -->|parts-stock| pc
```

### 4.1 トピックとメッセージへの追加【提案】

トピック名と主な項目は request.md のとおりです。次を足します。

| メッセージ | 追加する項目 | 理由 |
| --- | --- | --- |
| `request-production-order`、`request-work-order` | `extraSeconds`、`deliveryOption` | request.md の本文は「含める」とするが、表にない |
| 工程進捗 | `orderId`、`lineItemId`、`simulated` | 共通キーでの追跡、模擬製造の区別 |
| 納期見込みのキー | `"w{白}-r{赤}"` の文字列 | キーの形を固定する |
| 生産実績 | `failureReason`（省略可） | 不良と工程失敗と取消の区別 |

### 4.2 各アプリの要点

**production-control**

- 引き当て可能数 = 倉庫在庫の色ごとの数 − 未出庫の引き当て数。出庫の完了で、引き当てを在庫の減少に置き換えます（二重に引かない）。
- 計画は受付順です。指図を1件ずつ工程の所要時間で割り当て、共用の VGR は重ならないようにします。計画は純粋な関数にして、段階3で最適化に差し替えられるようにします。
- 特急（段階2）は、確定済みの指図の終了予定が変わらない場合だけ、前に入れます。
- 納期見込みは、54通りを計画の変更のたびに計算し、コンパクションするトピックに書きます。`expiresAt` は計算から 60 秒【提案】とし、変更がなくても 30 秒ごとに再発行します。
- 不良は、仕分けの `detectedColor` が指図の色と違うことで判定し、1回だけ作り直します。工程の失敗とタイムアウトは、承認画面で作り直しか取消を選びます（E-04）。
- 確定した納期が回答より遅れる場合は、承認画面で承認してから公開します（E-07）。

counter は [apps/counter.md](apps/counter.md)、factory は [apps/factory.md](apps/factory.md) にまとめます。

## 5. 工場のモック

### 5.1 構成

```
factory
 ├─ order              設備の形式の指示の受付 (変換はファサード、2.4)
 ├─ publish             進捗の発行、切断中の保存と再送
 └─ equipment: EquipmentDriver（差し替え）
      ├─ SimulatedDriver       （段階1）
      └─ FischertechnikDriver  （段階3。実機の通信仕様は未調査）
```

### 5.2 設備の形式【提案、Q3】

実機の形式が未定なので、わざと共通形式と違う形にします（変換が意味を持つように）。場面5では、項目名と単位を変えた版を追加します。

```json
{ "job": "WO-000123", "slot_color": "W", "try": 1, "mpo_ms": 12000, "prio": 0 }
```

```json
{ "job": "WO-000123", "station": "SLD", "event": "END", "ts": 1798000000000, "color": "W" }
```

### 5.3 模擬設備の状態と生成方法

設定ファイル `sim-factory.yaml`（数値はすべて仮。実機で測って直します）:

```yaml
seed: 42
warehouse:            # 3x3。白5、赤3、青1（青は色違いの実演用）
  A1: W
  A2: W
  A3: W
  B1: W
  B2: W
  B3: R
  C1: R
  C2: R
  C3: B
stations:             # ms。jitter は ±割合
  HBW: {process: 出庫,   duration: 5000, jitter: 0.1, capacity: 1}
  VGR: {process: 搬送,   duration: 4000, jitter: 0.1, capacity: 1}
  MPO: {process: 加工,   duration: 8000, jitter: 0.1, capacity: 1}   # + extraSeconds
  SLD: {process: 仕分け, duration: 3000, jitter: 0.1, capacity: 1}
faults:               # 既定は無し。進行者の操作か API で1回分を予約する
  wrongColorNext: false
  stationFailureNext: null
virtualLine:
  enabled: true       # 9個を超える分。在庫は実機側と別に持つ
  speedFactor: 1.0
autoRefill: false
```

| 生成するもの | 生成方法 | `eventId` の元 |
| --- | --- | --- |
| 工程進捗 | 指図ごとに、4工程の開始と完了を順に発行。仕分けの完了に `detectedColor` を付ける | `workOrderId` + 工程 + phase |
| 設備状態 | ステーションの状態が変わったとき（`IDLE` / `BUSY` / `ERROR`）。起動時と 30 秒ごとにも発行 | 設備 ID + 状態 + 変化した時刻 |
| 倉庫在庫 | 起動時に9棚すべて、以後は出庫と初期化のたび。棚の位置をキーにコンパクション | 棚の位置 + `updatedAt` |

- 乱数は `seed` と `workOrderId` から決めるので、同じ指図は同じ所要時間になります。
- 時刻は実時刻です。テストでは時計を差し替え、待たずに進めます。
- 色違いは、倉庫の色の情報を誤らせるのではなく、仕分けの検出値を変えて起こします。青の棚は、実機の実演に合わせた表示用です。
- ステーションの状態と指図の進み具合は保存し、再起動しても続きから進めます。
- 管理 API: `POST /sim/reset`（在庫と指図を初期化、N-08）、`POST /sim/faults`、`GET /sim/state`。認証を付けます（N-16）。
- 在庫は赤が3個なので、デモの台本で足りるかを通し稽古で確認します。

### 5.4 工場との接続

段階1は、factory も Kafka に直接つなぎます。AMQ Broker と回線断（N-03、N-04）は段階2で入れます【提案、Q5】。そのため段階1から、接続先は SmallRye のチャンネル設定だけで切り替えられるようにし、発行は「ローカルに保存してから送る」形にします。

## 6. 実装の順番

| 順 | 内容 | 完了の確認 |
| --- | --- | --- |
| 0 | 要確認の回答、切り替え手順の判断 | Q の回答 |
| 1 | 新規2リポジトリの雛形、全トピックの Avro、OpenMetadata のデータ契約、`eventId` のテストベクタ | 互換性と契約の検査が通る |
| 2 | factory（変換と模擬工場） | 指図を手で入れて4工程が出る |
| 3 | production-control（在庫、計画、指示、実績、納期見込み、固定の部品カタログ） | 手元で生産指示から実績まで |
| 4 | counter の明細特定の修正と生産管理との接続 | 注文から counter の完了まで（画面は現状のまま） |
| 5 | counter の注文追跡、web の進捗、配送完了、納期の表示 | 場面1の通し（固定メニュー） |
| 6 | web の構成画面、サーバー側の検査、観客ページ | QR コード注文を含む場面1 |
| 7 | ファサード (qdca10 / qdca10pro)、factory の入力の変更、production-control の B への配置 | 手元で counter の指示から工程進捗まで |
| 7b | order-events の改修、配備、工場連携の有効化（承認後） | クラスタで場面1 |
| 8 | 段階2: AMQ Broker と拠点の分離、Console、公開前の検査、分析、壊してみる、特急 | 場面2、3、6 |
| 9 | 段階3: AI ①②、実機 | 場面4、5 |

順番4は、配送までの経路を早く確かめるために、画面の改修より先にします。順番7の Flink の改修は、仮名化がないと個人名が公開されるので、観客の注文を受ける前に必要です（観客の注文はニックネームだけにします）。

## 7. テスト方針

| 層 | 対象 | 方法 |
| --- | --- | --- |
| 単体 | 状態遷移（順不同、重複）、引き当て、計画（設備の重複と工程順の違反がない）、`eventId`、価格と組み合わせ | JUnit、時計を差し替える |
| 単体（性質） | 計画、注文状態 | ランダムな入力で、不変条件を確認する |
| アプリ | 各モジュールの入出力、二重受信、再起動後の継続 | `@QuarkusTest`、in-memory コネクタ、H2（CI に Docker がない前提） |
| 契約 | Avro の互換性、契約と所有者と品質条件 (OpenMetadata)、項目の削除と改名の検出 | CI の検査、ArgoCD の品質ゲート |
| 回帰 | counter の明細特定、`orders-in` の追加項目、web の既存テスト | 既存のテストに追加 |
| 結合 | 手元の Kafka と PostgreSQL で、全モジュールと模擬工場 | docker compose。正常系と E-01〜E-06、E-10 |
| Flink | 仮名化（名前が出力に現れない）、追加項目、古い形式の入力 | 手元の Flink で SQL を流して出力を確認 |
| 画面 | 場面1の通し | ブラウザで確認。既存の E2E は qdca10 の完了が前提なので見直す |
| 性能（段階2） | N-01、N-02、N-11〜N-14 | 専用の負荷トピック。在庫と工場に影響させない |

合格の中心は、「同じイベントを2回流しても結果が同じ」「途中で1つのアプリを再起動しても完了する」の2つです。

## 8. 要確認（仕様から決まらない点）

| # | 確認すること | この設計の仮定 | 影響 |
| --- | --- | --- | --- |
| Q1 | 「工場側はモック」の範囲 | **決定（2026-12-24）:** 設備だけ模擬。形式変換と設備接続は本物 | － |
| Q2 | 新しいアプリの置き場所 | **決定（2026-12-24）:** アプリごとにリポジトリを分ける | － |
| Q3 | 設備側の指示の形式 | 5.2 の独自形式 | 実機の仕様が分かれば、合わせて直す |
| Q4 | 既成デモと同じ環境で切り替えるか、別の環境にするか。A/B/C サイトとクラウド、DC の対応 | 切り替え式。クラウド = A サイト。DC は未定 | 別環境なら模擬製造との切り替えは不要 |
| Q5 | 段階1で AMQ Broker を使うか | 使わない（段階2） | 使う場合は、順番2で接続を作る |
| Q6 | 仮名化の対象と方式 | `lineItem.name` と `loyaltyMemberId`、秘密の値を混ぜたハッシュ | request.md の該当の記述の修正が必要 |
| Q7 | 段階1の場面1は特急を見せるが、「決める必要がある事項」は段階1を通常納期のみとしている | 段階1は通常納期のみ | 両方必要なら、順番3に特急を足す |
| Q8 | Apicurio の版（仕様は 3.3、既成デモは 2.6 の API を使用） | 段階1は現行の版のまま | 上げる場合は、全クライアントの確認が必要 |
| Q9 | 注文の時系列表示（F-18）の担当と段階 | 段階1の counter | Console に置くなら段階2 |
| Q10 | order-events の切り替えで、Iceberg の重複をどう扱うか | 実装前に判断する | 切り替え手順が決まらない |
| Q11 | 鮮度 5 秒と、exactly-once の 10 秒間隔の両立 | 実測してから間隔を調整 | 短くすると負荷が増える |

このほか、request.md の「決める必要がある事項」の【仮】（作り直し1回、配送完了まで10秒、指図は明細1つにつき1件など）は、そのまま採用しています。
