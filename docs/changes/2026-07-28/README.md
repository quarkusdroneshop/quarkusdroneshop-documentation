# 作業ログ: QDCA10/QDCA10pro Assembly Lead Time データプロダクト安定化 (2026-07-28)

対象: [OpenMetadata](https://github.com/nmushino/datamesh-ai-agent-platform) のデータ契約失敗調査を起点に、`assembly-lead-time-qdca10` / `assembly-lead-time-qdca10pro` データプロダクトの実データ検証と、注文が "In progress" のまま止まる不具合の end-to-end 修正を行った。

## 1. 発端: OpenMetadata データ契約の失敗と検証方法の見直し

- `assembly-lead-time-qdca10` のデータ契約が失敗していた原因を追う過程で、OpenMetadata の Data Contract `semantics` ルールは **SQL ベースの実データ検証ではなく、メタデータ/JSON-Logic レベルのルール評価**であることが判明した。実データの行レベル検証には `dataQuality/testCases` + `TestSuite` タイプの ingestion pipeline が必要。
  - ハマりどころ: `ingestionPipelines` 作成時の `sourceConfig.config.type` は文字列 `"TestSuite"` が正しく、`"TestSuitePipeline"` ではない(誤ると pydantic バリデーションエラーが44件発生する)。
- Trino → Lakekeeper (Iceberg REST Catalog) 接続では `iceberg.rest-catalog.warehouse=dataproducts` の指定が必須(未指定だと空文字列のwarehouseとして扱われ全クエリが失敗する)。
- qdca10 → qdca10pro の順でテストケース・テストスイートを作成し、「テーブルが空でも成功してしまう」検証の甘さを是正(`tableRowCountToBeBetween` min=1 を含む6件構成に変更)。

## 2. Flink パイプライン設計の簡素化

- 当初 `qdca10-in` 等 dev 専用トピックを前提にした設計だったが、実データ調査の結果:
  - **PLACED**: サイトA local の `dataproduct-order-events`(Avro-Confluent)の `LINE_ITEM_STATUS_CHANGED` / `lineItem.assemblyLine=QDCA10` から抽出
  - **FULFILLED**: QDCA10/QDCA10pro はサイトB (sandbox2372) で稼働し、自身の `orders-up` トピックに出力。MirrorMaker2 でサイトAに `shop-bsite.orders-up` としてミラーされる
  - という単純な2ソース構成に簡素化した(`datamesh-dataproducts/assembly-lead-time-qdca10` 参照)。
- 同一トピックを1ジョブ内で2回読む際、`properties.group.id` を共有すると **片方のソースがパーティション未割当のまま無反応になる**バグを確認。ソースごとに一意な `group.id` サフィックス(`-placed` / `-fulfilled`)を付与して回避。

## 3. 「注文が In progress のまま止まる」不具合の調査と修正

複数の独立した原因が積み重なっていた。

### 3.1 根本原因: Web (`quarkusdroneshop-web`) の `shop.js` が `itemId` を送信していなかった

- 明細(line item)の `itemId` は `dataproduct-order-events` (PLACED) と `orders-up` (FULFILLED) を突合する唯一のキーだが、ブラウザ側の `shop.js` がカート追加時・即時注文時のどちらの経路でも `itemId` を採番せずにサーバへ送信していた。
- Java 側 (`OrderLineItem`, `OrderService`, `RestResource` 等) には元々 `itemId` の受け皿は存在しており、バグはフロントエンドのみ。
- 修正: `shop.js` の2箇所([js/shop.js](../../../../quarkusdroneshop-web/src/main/resources/META-INF/resources/js/shop.js) 相当)で `uuidv4()` により `itemId` を採番するよう変更。
  - PR: `quarkusdroneshop-web#1`(ブランチ `fix/web-line-item-itemid`)

### 3.2 副次的に発覚・修正した CI/ビルド不具合(quarkusdroneshop-web)

ビルド時に無関係な既存の失敗3件が発覚したため、あわせて修正:

1. **ArchUnit 許可リスト漏れ**: `Infrastructureの依存範囲チェック` ルールに `io.apicurio..` / `org.apache.avro..` が未登録で、`Customer360Deserializer` が違反扱いになっていた → 許可リストに追加(PR #2)。
2. **Tekton パイプラインの GOALS パラメータ誤り**: `maven-unit-test` タスクの `-Dtest=!ArchitectureTest+!*E2E*` が `+` 区切りで、POM 側の除外設定(`,` 区切りが正)を上書きしてしまい、Docker が使えない Tekton サンドボックスで E2E テストが実行され失敗していた → `,` 区切りに修正(Pipeline リソースへ直接パッチ)。
3. **`KafkaTestResource` のチャンネルモック漏れ**: `rewards` / `customer-360` / `customer-360-history` の incoming チャンネル、`orders-up` の outgoing チャンネルが in-memory 切り替え対象から漏れており、`DashboardResourceTest` が実 Kafka 接続を試みて CI で失敗していた → 追加(PR #3)。

### 3.3 Flink `order-events` ジョブの Kafka Exactly-once トランザクション ID 衝突

- TaskManager OOM 対応でメモリを 1024m → 3072m に増強した際、FlinkDeployment 全体が再デプロイされ、実行中の全ジョブ(component-stock 系4本 + order-events)が失われ再投入が必要になった。
- 再投入後、`sink.transactional-id-prefix` が過去セッションと同じ値のままだったため、新しいプロデューサーが `INITIALIZING` のまま停止し、**ジョブ全体のチェックポイントが失敗し続け、どのシンクも一切コミットされない**状態になった(orders-up や eighty-six だけでなく無関係なシンクも巻き込む)。
- 修正: プレフィックスのバージョンサフィックスを `-v2` → `-v3` に更新して再投入。チェックポイント成功率が回復。

### 3.4 サイトB MirrorMaker2 のメタデータ停滞

- サイトBの MM2 (`mm2-extended-mirrormaker2-0`) が、ブローカー再起動後の古いパーティションリーダー情報をキャッシュしたままになり、内部トピック `mm2-offset-syncs.shop-bsite.internal` に対して `NOT_LEADER_OR_FOLLOWER` を出し続け、実データのミラーリングが停滞していた。
- 修正: MM2 Pod を削除して強制再起動(非破壊、コミット済みオフセットから再開)。ミラーリング遅延が急速に解消。

### 3.5 検証

上記 3.1〜3.4 をすべて修正後、実際にブラウザから注文を投入し、PLACED イベントがサイトAの `dataproduct-order-events` に記録 → MirrorMaker2 経由でサイトBの `shop-asite.dataproduct-order-events` にミラー → QDCA10 が消費して `OrderTicket received` ログと、同一 `itemId`(`lineItemId`)を持つ `OrderUp`(FULFILLED)イベントが出力されることを end-to-end で確認した。

### 3.6 Web の HTTPS 化

- デプロイ済み Web アプリが `Application is not available` になっていた件は、デプロイ不具合ではなく Route に TLS 終端が設定されていなかっただけ(counter サービスと同様 HTTP-only 構成)。
- 要望に応じ、既存 Route を削除・再作成せず in-place で `oc patch route web --type=merge -p '{"spec":{"tls":{"termination":"edge","insecureEdgeTerminationPolicy":"Redirect"}}}'` を適用し、同一ホスト名のまま HTTPS 化(HTTP は 302 リダイレクト)。

## 4. 発覚した別課題: QDCA10 の特定品目の在庫が誤って0になる問題(調査中)

- `QDC_A104_AT` が実在庫があるにもかかわらず継続的に `Out of Stock` (eighty-six) 判定されることが判明。
- QDCA10 は Pod 起動ごとに一意な `group.id`(`qdca10-component-stock-group-${HOSTNAME}`)で `dataproduct-component-stock-quantity`(圧縮トピック)を `earliest-offset` から全件読み直し、在庫スナップショットを再構築する設計になっている(過去に固定 `group.id` で「全品目が eighty-six になる」不具合があったための対策、コード内コメントに記載あり)。
- 本セッション中の障害復旧作業で `order-events` ジョブを複数回 `earliest-offset` から再投入したことにより、過去の注文が再処理され、`QDC_A104_AT` の在庫が実際に(正当な計算ロジックの結果として)二重に減算され、圧縮トピック自体の最新値が枯渇した可能性が高いと推測している。
- QDCA10 自体のロジックは正しく動作しており、根本原因は今回の障害復旧作業の副作用によるデータ状態の破損である可能性が高い。**この課題は本ログ作成時点で未解決**。対応候補は、正しい実在庫数での補充イベント(`inventory-out` 経由の RESTOCK)発行だが、実際の数量はビジネス側確認が必要なため保留。

## 関連リンク

- [datamesh-dataproducts/assembly-lead-time-qdca10](https://github.com/nmushino/datamesh-dataproducts/tree/main/assembly-lead-time-qdca10)
- [quarkusdroneshop-web PR #1](https://github.com/quarkusdroneshop/quarkusdroneshop-web/pull/1) — itemId 採番修正
- [quarkusdroneshop-web PR #2](https://github.com/quarkusdroneshop/quarkusdroneshop-web/pull/2) — ArchUnit 許可リスト修正
- [quarkusdroneshop-web PR #3](https://github.com/quarkusdroneshop/quarkusdroneshop-web/pull/3) — KafkaTestResource チャンネル追加
