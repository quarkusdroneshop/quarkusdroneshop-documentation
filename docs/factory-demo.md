# ドローン受注生産デモ (工場デモ) の構成と状況

要件の正は [要件定義書](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/request.md) (非公開のリポジトリ)、設計は [設計書](factory/design.md) です。この文書は、その要約と、2026-12-26 に確認した状況です。画面の操作は [操作マニュアル](manual/README.md) を参照してください。

## 目的

受注、生産管理、製造の3つのドメインが、自分のデータをデータプロダクトとして公開し、注文から配送までをつなぐデモです。見せることは次の4つです。

1. 新しい利用者がすぐ使える
2. 変更で他の部門を壊さない
3. 設備が変わっても影響が広がらない
4. 量と利用者と拠点が増えても、遅くならない

## 構成

```
counter (A) → production-control (B) → qdca10 / qdca10pro (B: ファサード) → factory (F)
```

| サイト | アプリ |
|---|---|
| A (受注) | web、counter |
| B (生産管理とバックオフィス) | production-control、qdca10、qdca10pro、inventory |
| C (本部) | homeoffice、homeoffice-ui、homecustomer-ui |
| F (工場) | factory。F クラスタができるまでは、模擬工場を B に置く |
| DH (共通基盤) | Datamesh Console (OpsManager を含む)、OpenMetadata、Developer Hub、AI Agent Platform、Keycloak、OpenShift AI (モデルのサービング) |

- DH は注文の流れに入りません。A、B、C のデータプロダクトのカタログと契約の管理、利用申請、止めた変更の表示、カオスモンキーの操作を受け持ちます。
- 生産管理は、工場に依存しない形式の製造指示を出します。設備の形式への変換は qdca10 / qdca10pro が持ちます。
- 模擬にするのは設備だけです。
- トピックは、指示と返事 (`request-` / `response-`) と、データプロダクト (`dataproduct-`) を分けます。

## 要件から変えた点

| 変更 | 実装 |
|---|---|
| パーツの選び方 | 「機材 → カラー → オプション → 見積りと注文」の順。必須のパーツ区分はない |
| 接続アダプター、注文追跡 | 別アプリにせず counter に入れた |
| トピックの接頭辞 | `cmd-` から `request-` / `response-` へ |
| データ契約の管理 | Git ではなく OpenMetadata で管理し、CI と ArgoCD の品質ゲートで差し止める |
| qdca10 / qdca10pro | 停止せず、工場の手前のファサードにする |
| 在庫切れの注文 | 断らずに受け付け、補充の時間を納期の目安に足す (ワークの棚の在庫は除く) |

## 状況 (2026-12-26)

クラスタは読み取りだけで確認しました。画面の操作や注文の通し確認は、この確認には含みません。

| 項目 | 状況 |
|---|---|
| A | web、counter が稼働。counter の工場連携は有効 (`DRONESHOP_FACTORY_ENABLED=true`) |
| B | production-control、factory (模擬)、qdca10、qdca10pro、inventory が稼働。ファサードは有効。サイト間の複製 (MirrorMaker2) は Ready |
| C | homeoffice、homeoffice-ui、homecustomer-ui が稼働 |
| DH | Datamesh Console、OpenMetadata、Developer Hub、AI Agent Platform、Keycloak の Deployment / StatefulSet があることを確認 (各画面の動作は、この確認に含まない) |
| F | 未作成 |

残っている作業は [残件](#残件) にまとめます。

## 残件

### 配備と確認

2026-12-26 の昼ごろの状態です。

| 内容 | 状況 |
|---|---|
| production-control の配備 | 反映済み。部品表は「対応表と在庫」の画面に統合した。標準構成を開くリンクも反映した (画面は未確認。品質ゲートの指摘 2 件のため、手で Sync した) |
| Datamesh Console の配備 (DH) | 反映済み。利用申請、止めた変更、カオスモンキーの画面を含む (画面名の変更「カオスモンキーテスト」→「カオスモンキー」は未反映) |
| ArgoCD の OutOfSync (A、C) | 内容は反映済み。残っているのは、不要になった古い ConfigMap と Job (A: `datamesh-order-events`。C: `datamesh-assembly-lead-time-qdca10`、`-qdca10pro`、`datamesh-real-time-sales-trends`) |
| ArgoCD の比較エラー (B) | 解消 (アプリケーションコントローラーの再起動) |
| クラスタでの通し確認 (QR コード注文、部品表による在庫の引き当て、購入履歴) | 確認済み |

### 実装済みで、反映または確認が残るもの

| 内容 | 要件 | 残っていること |
|---|---|---|
| 使う側の利用申請と承認 (Console) | F-12、場面2 | DH に反映済み。画面での申請と承認の確認。承認しても Kafka の接続は制限しない (認証なし)。承認者が所有チームかは確かめない |
| 配備前に止めた変更と、影響を受ける利用者の Console 表示 | F-26、場面3 | 画面は DH に反映済み。品質ゲートから知らせる Pipeline 定義の適用と、列名の変更で止まることの確認 |
| 納期遵守分析 (`dataproduct-delivery-performance`、homeoffice の「納期遵守」画面) | F-15 (必須) | B に反映し、ジョブが動いて明細 13 件が出たことを確認。Iceberg と Trino で値を読む確認、Trino の view の作成、C の homeoffice の backend と UI のビルドと配備が残る |
| カオスモンキー (回線の切断、アプリの停止、負荷、定常状態の測定と判定) | F-20、場面6 | 画面は DH に反映済み。接続先、トークン、権限 (`deploy/demo/rbac.yaml`) の設定と、実際の停止と復旧の確認 |
| 注文追跡のデータプロダクト定義 (`dataproduct-order-tracking`) | F-03 | 定義を登録した。処理は counter が担うので、配備するものはない |

### 2026-12-28 の更新

inventory の在庫は再起動しても残る。homeoffice の「システム」「設定」の画面を作り直した。データの初期化 (F-20 の一部) はコードを配備したが、実環境では未実行。詳しくは [変更の記録](changes/2026-12-27_28/README.md)。

### 要件のうち未実装

| 内容 | 要件 |
|---|---|
| 利用側のサービス (納期遵守分析) の停止、ネットワーク遅延とパケットロス | F-20、場面6 |
| 効果のカウンターのうち 4 項目 (使い始めるまでの時間、提供元の改修件数、失われた件数、画面への反映時間)。実装済みは、止めた変更の数だけ | F-21 |
| 工場と DC の間の AMQ Broker と、回線断への備え | N-03、N-04 |
| 性能と同時利用の測定 | N-11〜N-14 |
| AI による計画の作成、変換ルールの作成支援 | A-01〜A-09、場面4、5 (段階3) |
| 実機のドライバー | 段階3。実機の通信仕様は未調査 |

### 品質と運用

| 内容 |
|---|
| データ契約の OpenMetadata への取り込みと、実際の OpenMetadata での品質ゲートの確認 |
| 工場連携の E2E テストがない (品質ゲートの E2E の項目は0件で通る) |
| 機材の在庫は引き当ても消費もしない。画面の残数は引き当て済みの分を引いていない |
| 切り替え前の生のトピックと Iceberg の過去の行に、実名が残る |

### 画面で気づいた点

| 内容 |
|---|
| ショップのトップは「24 機種」だが、部品カタログは9機種 |
