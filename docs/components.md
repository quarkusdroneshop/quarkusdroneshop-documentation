# コンポーネント詳細

QuarkusDroneShop の Data Mesh 化を構成する主要コンポーネントの詳細である。全体像は [README.md](../README.md) を参照。

直近の変更の記録: [2026-12-08〜12-15 の A/B/C/DH クラスターとアプリの変更](changes/2026-12-08_15/README.md)(リポジトリごとの記録つき)。

## quarkusdroneshop-ansible

https://github.com/quarkusdroneshop/quarkusdroneshop-ansible

OpenShift 環境構築を自動化するリポジトリ。Ansible Playbook と複数のシェルスクリプト(`script/*.sh`)により、ミドルウェアのインストールからアプリデプロイまでを一括管理する。

### 役割

- **3サイト構成の基盤**: Aサイト(quarkusdroneshop-web, quarkusdroneshop-counter)/ Bサイト(production-control, qdca10, qdca10pro, inventory, factory)/ Cサイト(homeoffice-backend, homeoffice-ui, homecustomer-ui)それぞれに対して `./script/ocpdeploy.sh setup` で環境を構築する
- **サイト間連携**: Skupper(VAN)によるサイト間ネットワーク接続、Kafka MirrorMaker2 によるトピックミラーリング
- **データプロダクト基盤**: Flink Kubernetes Operator + Trino(Helm)のセットアップ、Apicurio へのスキーマ登録、Flink ジョブの投入(`ocpdeploy.sh dataproducts *`)
- **MCP Gateway**: Red Hat Connectivity Link(rhcl-operator)のインストールと、Gateway/HTTPRoute/AuthPolicy/RateLimitPolicy のデプロイ(`script/connectivitylink.sh`)
- **RHDH / OpenMetadata / AI Agent Platform**: オプションの RHDH サイトとして、Developer Hub・OpenMetadata・AI Agent Platform をデプロイする(`script/developer-hub.sh`, `script/openmetadata.sh`, `script/aiagent.sh`)

### なぜこの構成か

複数サイトにまたがるドメインサービスを個別に手作業で構築すると、環境ごとの設定差異(ドメイン名、証明書、トークン等)が蓄積し再現性が失われる。すべてのセットアップ手順をコード化することで、3サイトのどれであっても同じ手順で同じ結果を再現できるようにしている。

---

## quarkusdroneshop-production-control

https://github.com/quarkusdroneshop/quarkusdroneshop-production-control

生産管理のアプリ (B サイト、Quarkus、PostgreSQL)。

- **受信:** `request-production-order`、`response-work-order`、工場の進み具合・設備・倉庫のデータプロダクト、部品の在庫
- **送信:** `response-production-order`、`request-work-order`、部品カタログ・納期見込み・生産計画・生産実績のデータプロダクト
- **部品:** 注文の部品を引き当て、足りなければ「補充待ち」にする。良品が完了すると、消費の指示を inventory へ送る
- **特急:** ほかの注文の回答納期を超えない範囲で、前に割り込む
- **画面:** `/admin` (判断待ち、設備の状態、部品カタログ)、`/admin/matrix` (対応表)、`/admin/stock` (在庫と、補充の依頼の承認)。Keycloak の `operator` ロールが必要

---

## quarkusdroneshop-factory

https://github.com/quarkusdroneshop/quarkusdroneshop-factory

模擬工場 (Quarkus、H2)。工場クラスタ F ができるまでは B サイトで動かす。

- **受信:** `request-factory-job` (設備の形式の指示)
- **送信:** `response-factory-job`、`dataproduct-process-progress`、`dataproduct-equipment-status`、`dataproduct-warehouse-stock`
- **模擬:** 出庫、搬送、加工、仕分けの4工程。模擬なのは設備だけで、`EquipmentDriver` を差し替えると実機につながる
- **管理 API:** `/sim/state`、`/sim/reset`、`/sim/faults` (`X-Admin-Token` が必要)

---

## quarkusdroneshop-homecustomer-ui

https://github.com/quarkusdroneshop/quarkusdroneshop-homecustomer-ui

顧客プロファイル (Customer 360) の画面 (C サイト、React + TypeScript)。homeoffice の GraphQL (`customer360`、`customerPurchases`) から、顧客の情報と購入履歴を表示する。最初は仮名化した表示で、画面の切替で解除できる。画面は1つで、データの更新はしない。

---

## datamesh-dataproducts

https://github.com/nmushino/datamesh-dataproducts

QuarkusDroneShop におけるドメイン間のイベント処理・データアクセスを、既存サービス間の直接連携(生 Kafka トピックの相互購読)から **データプロダクト経由** に切り替えるための基盤である。

### 方針

- **ドメインをまたぐデータ連携は、必ずデータプロダクト経由とする。** ドメインサービス(inventory / qdca10 / qdca10pro / homeoffice / web / counter 等)が他ドメインのトピックや DB を直接購読・参照することを禁止する
- **Kafka を中心に据える。** ドメインの生イベントを取り込み、加工した結果を Kafka トピック(および Iceberg テーブル)として再公開する
- **スキーマは Apicurio Service Registry で一元管理**し、互換性モード `BACKWARD`(可能な範囲で `BACKWARD_TRANSITIVE`)を強制する
- 採用技術: **Apache Flink**(Stream Processing、正規化・集計・join)、**Apache Iceberg**(Table Format、Time travel・監査対応)、**Trino**(SQL Query Engine、`dataproducts.*` スキーマの公開ビュー経由でのみアクセス許可)

### データプロダクト一覧

定義は18件です。

#### Flink などで作るもの (10件)

| データプロダクト | サイト | 内容 |
|---|---|---|
| [OrderEvents](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-order-events) | A | 全ドメインの注文イベントを正規化・統合した、データプロダクト基盤のハブ |
| [Real-time Sales Trends](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-real-time-sales-trends) | C | 商品別の売上をリアルタイムに集計 (5分、日次) |
| [Dataproduct Inventory Event](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-inventory-event) | B | 在庫の増減イベントから、部品 (SKU) 別の現在庫と履歴を再構成 (旧名 Drone Component Stock) |
| [Inventory Analytics](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-inventory-analytics) | B | 部品の消費速度と欠品リスクを分析 |
| [Assembly Order Work](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-assembly-order-work) | B | Counter が QDCA10 / QDCA10pro に依頼した組立業務を、在庫と束ねた明細ごとの現在状態。注文の流れで Counter と組立の間に入る |
| [Assembly Line QDCA10](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-assembly-line-qdca10) / [QDCA10pro](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-assembly-line-qdca10pro) | B | 組立完了の通知 (`orders-up`) をガバナンス対象にしたもの。発行は QDCA のサービスで、Flink ジョブはない (旧名 Assembly Result) |
| [Assembly Lead Time QDCA10](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-assembly-lead-time-qdca10) / [QDCA10pro](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-assembly-lead-time-qdca10pro) | C | `PLACED → IN_PROGRESS → FULFILLED` の組立リードタイム |
| [Customer 360](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-customer-360) | B | OrderEvents から顧客プロファイルを作る。個人情報を含むため Trino 側でマスキングする |

#### アプリがトピックに直接発行するもの (8件)

生産管理と工場の方式で使います。Flink ジョブはありません。トピック名は `dataproduct-<名前>` です。

| データプロダクト | 発行するアプリ | 内容 |
|---|---|---|
| [Parts Catalog](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-parts-catalog) | production-control | 部品と組み合わせの条件 |
| [Parts Stock](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-parts-stock) | inventory | オプション部品の在庫 |
| [Delivery Estimate](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-delivery-estimate) | production-control | 納期の見込み |
| [Production Plan](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-production-plan) | production-control | 指図ごとの生産計画 |
| [Production Result](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-production-result) | production-control | 指図ごとの生産実績 |
| [Process Progress](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-process-progress) | factory | 工程の開始・完了・失敗 |
| [Equipment Status](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-equipment-status) | factory | 設備の状態 |
| [Warehouse Stock](https://github.com/nmushino/datamesh-dataproducts/tree/main/dataproduct/dataproduct-warehouse-stock) | factory | 倉庫の棚ごとの在庫 |

### ディレクトリと配備

- `dataproduct/dataproduct-<名前>/`: 定義 (`schema/`、必要に応じて `flink/`、`iceberg/`、`trino/`、`deploy/`)
- `sites/<asite|bsite|csite>/<名前>/`: サイトごとの値。ArgoCD の Application が参照する
- リリースは ArgoCD の Application `datamesh-<名前>` を手動で Sync する。スキーマの登録 (互換性違反は停止) のあと、Flink ジョブを入れ替える ([手順](https://github.com/nmushino/datamesh-dataproducts/blob/main/docs/argocd-release.md))
- 新しいトピックのデータプロダクト化は、Developer Hub → Datamesh Console の承認 → 検査 → ArgoCD の Sync の順に進める

### 認証・認可

- **認証は Keycloak(RHBK)に一元化。** Flink / Apicurio / Trino それぞれに個別資格情報を作らず、サービスアカウントクライアント経由の OIDC / Client Credentials で統一する
- **認可は Trino 側のアクセス制御で行う。** Keycloak は「誰であるか」の確定のみを担い、行/カラムマスキングのような認可判断は Trino の File-based System Access Control(将来的に OPA への切り替えを想定)で行う。これは `datamesh-ai-agent-platform` のガードレール方式(OPA + Keycloak)と意図的に揃えている

### なぜこの設計か

ドメイン間の直接連携(生トピック相互購読、DB直接参照)は一見手軽だが、ドメインが増えるほど「誰が何を購読しているか」が把握不能になり、スキーマ変更の影響範囲がわからなくなる。データプロダクトという明示的な境界を設けることで、ドメインの内部実装(Postgresスキーマ、トピック名等)を変更してもデータプロダクトの公開契約(スキーマ・ビュー)さえ守れば他ドメインに影響しない、という疎結合を実現する。

---

## datamesh-ai-agent-platform

https://github.com/nmushino/datamesh-ai-agent-platform

OpenShift AI 上で動作する、OpenMetadata を中心としたエンタープライズ AI エージェントプラットフォーム。

### ビジョン

> 「AIエージェントが、データの意味を理解し、メタデータを自律的に管理する世界」

スキーマの登録、データカタログの更新、品質ルールの設定は専門知識を要する反復作業であり、データチームのボトルネックになっている。AI エージェントがその作業を担うことで、データエンジニアが本質的な価値創出に集中できる環境を提供する。

**Before(現状)**: 開発者がDBスキーマを変更 → 手動でOpenMetadataに登録(1-2時間) → ドキュメント更新(30分) → 品質ルール手動設定(1時間) → レビュー待ち(1-2日)。合計 3-4時間 + 待機時間。

**After(あるべき姿)**: 開発者がDBスキーマを変更 → AI Agentが自動検出・登録(5分) → メタデータ・品質ルール自動生成 → 通知・承認フロー開始。合計 5分、人間の作業ゼロ。

### 設計原則

1. **Agent-First** — 人間が介入するのは「判断」だけ。定型作業はすべてエージェントが実行する
2. **Tool-First** — エージェントの能力は Tool の集合で定義される。Tool は OpenMetadata API / Quarkus API をラップした再利用可能な関数群。AI は推論のみを行い、外部システムへのアクセスはすべて Tool 経由
3. **Metadata-First** — すべてのビジネスエンティティは OpenMetadata に登録され、AI が検索・参照できる状態を維持する(データ資産の Single Source of Truth)
4. **Human-in-the-Loop** — 重要な変更(本番DBスキーマ変更、データ削除等)は必ず人間の承認を経る

### エージェント構成

`agent/orchestrator/` の LangGraph `StateGraph` が意図分類してエージェントへルーティングし、破壊的操作は `human_approval_node` で一時停止して承認を待つ。

| エージェント | 役割 |
|---|---|
| Orchestrator | 意図分類・ルーティング(Tool は持たない) |
| Schema Agent | OpenMetadata スキーマ/トピック登録、Kafka トピック作成・削除 |
| Search Agent | データ資産検索、リネージ、データ品質メトリクス(読み取り専用) |
| Registration Agent | 顧客/BOM の登録・検索・更新(Business API 経由) |
| Platform Ops Agent | OpenShift/Git/Filesystem 運用(実装済みだがオーケストレーターへの接続は未完了) |

### ガードレールアーキテクチャ

```
User → MCP Gateway (Connectivity Link) → Input Guardrail → Planner Agent
     → Policy Engine (OPA + Keycloak) → Tool群 → Output Guardrail
     → Human Approval → Audit Log
```

- **認証は Keycloak に完全委任**。MCP Gateway(Red Hat Connectivity Link)の `AuthPolicy` が `issuerUrl` 指定だけでトークン署名検証を行い、Gateway 側に認証ロジックを自前実装しない
- **認可は OPA Policy Engine の責務として残す**(Tool policy はコード側)
- **コスト制御**は Gateway の `RateLimitPolicy` で下限の歯止めをかけ、詳細なコスト計算は `ai-policy-gateway` の cost limiter が担う
- MCP サーバーは `mcp-server/` として実装され、既存の LangChain Tool をラップして Model Context Protocol(streamable-http)で公開する

### なぜ AI エージェントに任せるのか

メタデータ管理はルールベースの自動化(スクリプト等)だけでは、命名揺れや文脈依存の判断(「このカラムはPIIか」「この変更は互換性を壊すか」)に対応しきれない。自然言語で意図を理解し、Tool を組み合わせて判断できる AI エージェントに定型的な判断を委譲しつつ、影響が大きい操作は Human-in-the-Loop で人間の承認を必須にすることで、自動化のスピードと安全性を両立させている。

## datamesh-gangiperformancesuite

https://github.com/nmushino/datamesh-gangiperformancesuite

Quarkus 製の負荷テストツール (Gangi Performance Suite)。仮想ユーザーを段階的に増やし、どこまで耐えられるかをレポートする。データメッシュでは画面の応答の速さだけでは足りないため、注文が増えてもデータが欠けず、重複せず、決めた時間内に下流へ届くかまで確かめる。自分が管理している、または許可を得た環境にだけ使う。

- シナリオ: 画面操作の記録、HAR の取り込み、ステップの編集
- テスト: 性能・限界・耐久テスト、定期実行、前回との比較
- 監視: 複数クラスターの Pod、Quarkus の指標、ディスク
- データメッシュ: データの到達の確認、コンシューマーラグ、Trino でのデータプロダクトの評価

Podman と OpenShift で動く。使い方は、そのリポジトリの README を参照。

---

## 目標KPI(datamesh-ai-agent-platform 由来)

| 指標 | 現状 | 目標 |
|---|---|---|
| メタデータ登録リードタイム | 4時間 | 5分 |
| データカタログ充足率 | 40% | 95% |
| データ品質スコア | 65% | 90% |
| スキーマ変更追跡率 | 30% | 100% |
