# quarkusdroneshop-documentation

QuarkusDroneShop プロジェクト全体のドキュメントリポジトリである。各コンポーネントリポジトリの役割と、プロジェクト全体が目指す **Data Mesh 化** の目的・背景をまとめる。なお、このプロジェクトは[quarkuscoffeeshop](https://quarkuscoffeeshop.github.io) を引き継ぎ、リメイクしたものである。

- オリジナルサイト: [quarkusdroneshop.github.io](https://quarkusdroneshop.github.io)

## なぜ Data Mesh 化を目指すのか

QuarkusDroneShop はもともと、ドローン販売を題材にしたマイクロサービスのデモアプリケーションである。複数サイト(A/B/C)にまたがる複数のドメインサービス(quarkusdroneshop-web, quarkusdroneshop-counter, qdca10, qdca10pro, inventory, homeoffice-backend, homeoffice-ui, homecustomer-ui 等)が存在し、それぞれが独立してデータを保有している。

### Before: ドメイン間の直接連携が抱える課題

サービスが増えるにつれ、ドメイン間のデータ連携が次のような形で個別最適化されていった。

- あるドメインが他ドメインの Kafka トピックを直接購読する
- あるドメインが他ドメインの DB を直接参照する
- スキーマが各ドメイン内でバラバラに管理され、互換性が保証されない
- 「どのデータがどこにあるか」を横断的に把握する手段がない
- メタデータ登録・スキーマ変更の追跡が手作業で、リードタイムが長い(数時間〜数日)

これは典型的な「分散モノリス」的な結合であり、ドメインが増えるほど連携コストが指数関数的に増大する。

### After: Data Mesh の原則に基づく再設計

QuarkusDroneShop の Data Mesh 化は、以下の原則に基づいて進めている。

1. **ドメイン間のデータ連携は必ずデータプロダクト経由にする** — ドメインサービスが他ドメインの生トピックや DB を直接購読・参照することを禁止し、[datamesh-dataproducts](https://github.com/nmushino/datamesh-dataproducts) が定義する公開データプロダクト(Kafka topic + Iceberg table + Trino view)経由でのみ連携する
2. **メタデータを Single Source of Truth にする** — OpenMetadata を中心に、スキーマ・データ契約・データ品質ルール・リネージをすべて一元管理する
3. **メタデータ管理を AI エージェントに担わせる** — [datamesh-ai-agent-platform](https://github.com/nmushino/datamesh-ai-agent-platform) が、スキーマ登録・メタデータ検索・データ品質管理といった定型作業を自動化し、人間は「判断」だけに集中する
4. **すべてのアクセスをガードレール付きの Gateway 経由にする** — AI エージェントや外部の MCP クライアントからのアクセスは、Red Hat Connectivity Link (MCP Gateway) + OPA によるガードレールを経由させ、認証・認可・レート制限・監査ログを統一的に効かせる

### 原則の現状

上の原則は目標です。2026-12-26 の時点で、完全に守れているものはありません (原則1と3は一部、2は不十分、4はほぼ未対応)。詳しくは [原則の現状](docs/principles-status.md) を参照してください。

### 目標(KPI)

| 指標 | Before | After(目標) |
|---|---|---|
| メタデータ登録リードタイム | 数時間 | 5分 |
| データカタログ充足率 | 40% | 95% |
| データ品質スコア | 65% | 90% |
| スキーマ変更追跡率 | 30% | 100% |
| メタデータ登録工数 | — | 80% 削減 |
| データ資産の検索時間 | — | 90% 削減 |

## 全体アーキテクチャ

```
[Aサイト]                    [Bサイト]                [Cサイト]
quarkusdroneshop-web         production-control      homeoffice
quarkusdroneshop-counter     qdca10 / qdca10pro      homeoffice-ui
                             inventory               homecustomer-ui
                             factory (模擬工場)

         ↕ Skupper (VAN)  ↕ KafkaMirrorMaker2 ↕

              ドメインの生イベントを直接購読しない
                          │
                          ▼
        ┌─────────────────────────────────────┐
        │   datamesh-dataproducts (データプロダクト層)  │
        │   Flink (正規化・集計) → Iceberg → Trino (公開ビュー) │
        └─────────────────────────────────────┘
                          │
                          ▼
[RHDHサイト (オプション)]
  Red Hat Developer Hub (Backstage) ── 開発者ポータル
  OpenMetadata ── メタデータ Single Source of Truth
  datamesh-ai-agent-platform ── AI エージェントによるメタデータ自動管理
        │
        ▼
  MCP Gateway (Red Hat Connectivity Link)
  ── 認証(Keycloak) / 認可(OPA) / レート制限 / 監査ログ
```

## コンポーネント一覧

| リポジトリ | 役割 |
|---|---|
| [quarkusdroneshop-ansible](https://github.com/quarkusdroneshop/quarkusdroneshop-ansible) | OpenShift 環境構築の自動化(Ansible + シェルスクリプト)。3サイト構成 (1 クラスタにまとめる構成も選べる)、Skupper、Kafka、MCP Gateway(Connectivity Link)、データプロダクト基盤(Flink/Trino)のセットアップを一括管理する |
| [datamesh-dataproducts](https://github.com/nmushino/datamesh-dataproducts) | ドメイン間のデータ連携を仲介するデータプロダクト定義。各データプロダクトごとに Avro スキーマ・Flink SQL ジョブ・Iceberg テーブル DDL・Trino 公開ビューを持つ |
| [datamesh-ai-agent-platform](https://github.com/nmushino/datamesh-ai-agent-platform) | OpenShift AI 上で動作する AI エージェントプラットフォーム。OpenMetadata を中核に、スキーマ登録・メタデータ検索・ビジネスデータ登録・プラットフォーム運用を専門エージェントが自動化する |
| [datamesh-console](https://github.com/nmushino/datamesh-console) | データメッシュの入口となる Web アプリ (Datamesh Console / OpsManager)。データプロダクトのカタログ・接続台帳・影響分析・用語集との突き合わせと、AI の提案を人が承認する画面 (変更検知)、Kafka Topic のデータプロダクト化の受付、自律改善 KPI を持つ |
| [datamesh-gangiperformancesuite](https://github.com/nmushino/datamesh-gangiperformancesuite) | 負荷テストツール (Gangi Performance Suite)。画面操作の記録などからシナリオを作り、限界の人数、データの到達時間・欠落・重複、Pod の状態を 1 つのレポートで見る |
| [developerhub-skeleton](https://github.com/quarkusdroneshop/developerhub-skeleton) | Red Hat Developer Hub のテンプレート (スケルトン)。新しいサービス・データプロダクトの依頼を Console へ出す |
| [tekton-pipelines](https://github.com/quarkusdroneshop/tekton-pipelines) | CI/CD の共通部品 (Tekton)・ArgoCD の定義・API 変更の検知 (`api-change-detection`) |

### ドメインサービス(Aサイト/Bサイト/Cサイト)

各サイトで稼働する、Data Mesh 化以前から存在するドメインサービス本体。これらのサービス同士が生の Kafka トピックや DB を直接参照し合わないようにすることが、Data Mesh 化の出発点になっている。

| リポジトリ | サイト | 役割 |
|---|---|---|
| [quarkusdroneshop-web](https://github.com/quarkusdroneshop/quarkusdroneshop-web) | A | Web フロントエンド。注文受付 REST API と、注文ステータスを SSE でリアルタイムに通知するダッシュボードを提供し、`orders-in` へ注文を発行して counter に渡す(Quarkus) |
| [quarkusdroneshop-counter](https://github.com/quarkusdroneshop/quarkusdroneshop-counter) | A | 注文調整サービス。Web から注文を受けて PostgreSQL に記録し、製造完了 (OrderEvents 経由) を Web に通知する。QDCA10/QDCA10pro への注文の通知は、OrderEvents (データプロダクト) 経由 |
| [quarkusdroneshop-qdca10](https://github.com/quarkusdroneshop/quarkusdroneshop-qdca10) | B | QD-A10 シリーズの製造の受け口。生産管理の製造指示を設備の形式に変えて工場へ送り、返事を戻す (ファサード) |
| [quarkusdroneshop-qdca10pro](https://github.com/quarkusdroneshop/quarkusdroneshop-qdca10pro) | B | QD-A10 Pro シリーズの製造の受け口。QDCA10 と同じ役割 |
| [quarkusdroneshop-production-control](https://github.com/quarkusdroneshop/quarkusdroneshop-production-control) | B | 生産管理。生産指示を受けて部品の在庫を引き当て、受付順に計画し (特急あり)、製造指示を工場へ送る。担当者画面 (判断待ち、部品カタログ、対応表と在庫) を持つ |
| [quarkusdroneshop-factory](https://github.com/quarkusdroneshop/quarkusdroneshop-factory) | B (将来は F) | 模擬工場。出庫、搬送、加工、仕分けの4工程を模擬し、進み具合・設備の状態・倉庫の在庫をデータプロダクトとして発行する。実機に差し替えられる |
| [quarkusdroneshop-inventory](https://github.com/quarkusdroneshop/quarkusdroneshop-inventory) | B | 在庫管理サービス。製造サービスからの欠品(86'd)イベントを受け、補充コマンドを処理する |
| [quarkusdroneshop-homeoffice](https://github.com/quarkusdroneshop/quarkusdroneshop-homeoffice) | C | 複数店舗の売上・注文データを集計する GraphQL API バックエンド(homeoffice-ui 向け) |
| [quarkusdroneshop-homeoffice-ui](https://github.com/quarkusdroneshop/quarkusdroneshop-homeoffice-ui) | C | ホームオフィス向けダッシュボード UI。売上チャート・注文ボード・在庫管理・納期遵守・システムの状態を表示する(React + TypeScript) |
| [quarkusdroneshop-homecustomer-ui](https://github.com/quarkusdroneshop/quarkusdroneshop-homecustomer-ui) | C | 顧客プロファイル (Customer 360) の画面。homeoffice の GraphQL から、顧客の一覧と購入履歴を表示する (最初は仮名化した表示) (React + TypeScript) |
| [quarkusdroneshop-reward](https://github.com/quarkusdroneshop/quarkusdroneshop-reward) | B | ロイヤルティのリワード (ポイント) を扱う新規マイクロサービス。仕様 (`specs/`) から AI エージェントが実装する評価の対象で、`rewards` トピックを出す |

いずれも Quarkus(homeoffice-ui と homecustomer-ui のみ React)で実装されており、ドメイン間はこれまで Kafka トピックの直接購読で連携していた。この直接連携を [datamesh-dataproducts](https://github.com/nmushino/datamesh-dataproducts) 経由に置き換えていくこと、及び最新のコンポーネント、ライブラリを整理し、最終的には、Enterprise Nervous System を目指す。

詳細は [docs/components.md](docs/components.md) を参照。

## 参考

- [docs/factory-demo.md](docs/factory-demo.md) — 工場デモの構成、状況、残件
- [docs/factory-interface.md](docs/factory-interface.md) — 工場との IF 項目と、模擬・実機の切り替え
- [docs/factory/](docs/factory/README.md) — 工場デモの設計書と画面案
- [docs/changes/](docs/changes/README.md) — 変更の記録と作業ログ
- [docs/provisioning.md](docs/provisioning.md) — プロビジョニング方法 (環境の構築)
- [docs/release.md](docs/release.md) — アプリのリリース方法
- [docs/manual/](docs/manual/README.md) — 操作マニュアル (画面キャプチャー付き)
- [docs/principles-status.md](docs/principles-status.md) — Data Mesh の原則の現状
- [docs/components.md](docs/components.md) — 各コンポーネントの詳細説明
