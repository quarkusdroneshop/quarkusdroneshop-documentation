# Data Mesh の原則の現状 (2026-12-27)

[README](../README.md) の4つの原則を、どこまで守れているかの記録です。原則は目標で、2026-12-26 の時点で完全に守れているものはありません。

確認の方法は、アプリの設定とコードの読み取りと、DH・C クラスターの読み取りです。実際のメッセージの流れは、削除した 2 つのトピックの件数、機体の補充の依頼、web の購読の有無を除いて、調べていません。

| 原則 | 判定 | 要点 |
|---|---|---|
| 1. 連携は必ずデータプロダクト経由 | おおむね対応 | 把握していた直接の連携はなくした。reward を使うときは置き換えが必要 |
| 2. メタデータを一元管理 | 不十分 | 用語と契約の正は git に移した。OpenMetadata への反映は手動 |
| 3. メタデータ管理は AI、人は判断 | 一部 | 監視と提案はあるが、登録は手作業のスクリプトが残る |
| 4. ガードレール付き Gateway 経由 | 一部 | MCP の入口は Gateway で認証と認可をする。監査ログも出力する。正しいトークンでの確認が残る |

## 原則1: データプロダクト経由の連携

2026-12-26 の時点で、把握していた直接の連携 (生トピックの購読、他ドメインの API の呼び出し) は、すべてなくしました。

次の点は残ります。

- web のリワード機能は、有効にすると B の生トピック `shop-bsite.rewards` を読みます (今は無効で、購読していません)。reward を配備するときに、データプロダクトに置き換える必要があります。
- 工場の流れの `request-` / `response-` トピックを「生トピックの購読」に含めるかは、原則で決めていません (下を参照)。

他ドメインの DB を直接参照する設定は、見つかりませんでした。

### 直した違反

| 違反 | 直し方 | 状況 |
|---|---|---|
| homeoffice が `dataproduct-order-events` に書いていた | 再試行の機能 (Support 画面の Retry ボタンと、書き込みの処理) をなくした。製造への送り直しは counter が自動で行う | 2026-12-26 に C へ反映済み |
| inventory が A の `shop-asite.inventory-in` を読んでいた | 購読を削除した。書き手がなく、トピックの件数は 0。在庫の補充は依頼トピックで受ける | 2026-12-26 に B へ反映済み |
| homeoffice が A の `shop-asite.loyalty-updates` を読んでいた | 購読を削除した。書き手がなく、トピックの件数は 0 | 2026-12-26 に C へ反映済み |
| homeoffice が B の inventory の REST API を呼んでいた (在庫の参照と補充) | 参照は在庫のデータプロダクトから読む。補充は依頼トピック `request-parts-restock` / `request-inventory-restock` に書き、C から B に複製して inventory が受ける ([設計](inventory-dataproduct-design.md)) | 2026-12-26 に反映済み。機体の補充の依頼が B で処理され、画面の値に反映されることを確認した。部品の補充は、実機では流していない |
| web が B の生トピック `shop-bsite.rewards` を読んでいた | リワードを有効にしたときだけ購読する (今は無効) | 2026-12-26 に A へ反映済み。購読がないことを確認した |

書き込んでいたイベントは `ORDER_PLACED` で、qdca10 / qdca10pro はこのトピックを読まないため、再試行は製造に届いていなかったと考えられます (コードからの判断で、実機では確かめていません)。

工場の流れの `request-` / `response-` トピックは、ドメインをまたぐ指示と返事です。これを「生トピックの購読」に含めるかは、原則では決めていません。

## 原則2: メタデータの一元管理

| メタデータ | 今の場所 |
|---|---|
| スキーマ | Apicurio Registry |
| 契約の検査 | datamesh-dataproducts の `tests/` |
| 接続の宣言 | datamesh-console の `products.json` |
| 用語、カタログ | OpenMetadata |

用語とデータ契約の正は git (`datamesh-dataproducts` の `metadata/`) です。2026-12-26 に書き出しました (用語 119、契約 18)。12-27 に `order-tracking` と `delivery-performance` の契約を足し、git では 20 件です (この 2 件は OpenMetadata に未登録)。
工場の 8 つの契約には、同日に利用条件とアクセス方針を足して反映しました。続けて、保持期間 (3 件) と鮮度の目標 (仮) を足しました。コンパクションのトピックの 5 件は SLA が空で、可用性と更新の間隔は根拠がないので入れていません。
OpenMetadata (1.13) は、データプロダクトの契約にスキーマと品質の条件を持てません。スキーマは `datamesh-dataproducts` の `.avsc` と Apicurio Registry で管理します。

メタデータごとの正の場所と、その案は [一覧](metadata-sources.md) にあります。

## 原則3: AI エージェントによる管理

- DH で watcher が15分ごとに動いています。
- 工場の用語とデータプロダクトの登録は、`openmetadata-register-*.py` を使います。
- KPI (登録のリードタイム、カタログ充足率など) の測定結果は、確認していません。
- 承認を通らない経路と、指標の案は [現状と指標の案](principle3-agents.md) にあります。

## 原則4: Gateway 経由のアクセス

| 項目 | 状況 |
|---|---|
| Connectivity Link | 2026-12-26 に DH へ MCP の Gateway (`mcp.<apps>`) と AuthPolicy (`ai-agent` レルム) を適用した。トークンなしと不正なトークンは 401。`admin` ロールの利用者だけを許可する。正しいトークンでの呼び出しは未確認 ([設計案](gateway-design.md)) |
| 構築 | `droneshop.sh up` の `gateway` ステージで作る (`ENABLE_MCP_GATEWAY=1` のときだけ)。作り直したクラスターでの通し実行は未確認 |
| 認可 | MCP の入口は、Gateway で `admin` ロールだけを許可する。orchestrator は、agent 内のポリシー (`agent/orchestrator/policy.py`) で判定。OPA は使っていない |
| 認証 | 有効 (`AUTH_ENFORCE=true`)。接続は Route から直接 |
| レート制限 | ユーザー単位の制限は、RHCL の不具合で未解決 (quarkusdroneshop-ansible の `docs/connectivity-link.md`) |

## 違反の巡回

`datamesh-dataproducts` の `principles/check.py` が、原則 1 と 2 をリポジトリから調べます。DH の CronJob `datamesh-principle-check` (`ai-agent-platform`) が毎日 6 時 (日本時間) に実行し、違反があれば Job が失敗します。

```
python3 principles/check.py --repos <リポジトリを並べたフォルダー>
```

- 2026-12-27 の結果は、違反 0 件です。
- デプロイ時の環境変数での上書き、コードの中で組み立てる接続先、原則 3 と 4 は調べません。「違反 0 件」は、違反がないことを示すものではありません。
- 通知はありません。結果は Job の状態とログで見ます。
- このスクリプトで見つけた `dataproduct-parts-stock` の所有の食い違いは、`products.json` の所有を `inventory` に直しました (Console に配備済み)。

## 残件 (2026-12-27 時点)

### 確認が残っているもの

| 内容 | 必要なもの |
|---|---|
| 原則4: MCP の Gateway を正しいトークンで確認する (`admin` は 200、他は 403、監査の行に利用者が出る) | 利用者本人のトークン |
| 原則4: `up` の `gateway` ステージを、作り直したクラスターで通しで実行する | クラスターの作り直し |
| 原則1: 部品の補充の依頼を、実機で流す | テストの依頼 1 件 |
| 原則2: `parts-stock` の OpenMetadata のドメインを `InventoryManagement` に移す (`openmetadata-move-domain.py`) | 利用者本人のトークン |
| 原則2: `order-tracking` と `delivery-performance` を OpenMetadata に登録する | 登録の作業と、利用者本人のトークン |
| 原則2: `openmetadata-apply-metadata.py` の作成と用語の反映 (契約の上書きは確認済み) | 作り直したクラスター、または試しの 1 件 |

### 判断が要るもの

| 内容 | 決めること |
|---|---|
| 原則1: 工場の `request-` / `response-` トピック | 「生トピックの購読」に含めるか |
| 原則2: 工場の契約の可用性と更新の間隔、コンパクションのトピックの保持 | 業務の条件 |
| 原則2: 工場の契約の所有チーム (`production` / `manufacturing`) | OpenMetadata のチーム (`Team A` / `Team B`) と合わせるか |
| 原則3: 承認を通らない経路 | PR のレビューの必須化などを行うか ([現状と指標の案](principle3-agents.md)) |
| 原則4: orchestrator の入口は Gateway を通らない | 原則の文と合わせるか |

### これから作るもの

| 内容 |
|---|
| 原則1: web のリワードを有効にする前に、B の生トピックをデータプロダクトに置き換える |
| 原則2: git から OpenMetadata への反映を、リリースの流れに入れる |
| 原則3: 登録のリードタイム (Console の `/api/proposals/metrics`) を定期的に記録する |
| 原則4: `down` に Gateway の削除を入れる |
| 巡回の結果を Console の「変更検知」に出す |

利用者ごとのレート制限は、RHCL の不具合のため対応できない。
