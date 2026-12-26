# Data Mesh の原則の現状 (2026-12-26)

[README](../README.md) の4つの原則を、どこまで守れているかの記録です。原則は目標で、2026-12-26 の時点で完全に守れているものはありません。

確認の方法は、アプリの設定とコードの読み取りと、DH・C クラスターの読み取りです。実際のメッセージの流れは、削除した 2 つのトピックの件数を除いて、調べていません。

| 原則 | 判定 | 要点 |
|---|---|---|
| 1. 連携は必ずデータプロダクト経由 | 一部 | 主な注文と工場の流れは守れているが、直接の連携が残る |
| 2. メタデータを一元管理 | 不十分 | 定義が複数の場所に分かれている |
| 3. メタデータ管理は AI、人は判断 | 一部 | 監視と提案はあるが、登録は手作業のスクリプトが残る |
| 4. ガードレール付き Gateway 経由 | ほぼ未対応 | Gateway が無い |

## 原則1: データプロダクト経由の連携

残っている直接の連携は次のとおりです。

| 使う側 | 直接使っているもの | 備考 |
|---|---|---|
| web (A) | B の生トピック `shop-bsite.rewards` | reward が未配備のため、そのまま |

他ドメインの DB を直接参照する設定は、見つかりませんでした。

### 直した違反

| 違反 | 直し方 | 状況 |
|---|---|---|
| homeoffice が `dataproduct-order-events` に書いていた | 再試行の機能 (Support 画面の Retry ボタンと、書き込みの処理) をなくした。製造への送り直しは counter が自動で行う | 2026-12-26 に C へ反映済み |
| inventory が A の `shop-asite.inventory-in` を読んでいた | 購読を削除した。書き手がなく、トピックの件数は 0。在庫の補充は REST で受ける | 2026-12-26 に B へ反映済み |
| homeoffice が A の `shop-asite.loyalty-updates` を読んでいた | 購読を削除した。書き手がなく、トピックの件数は 0 | 2026-12-26 に C へ反映済み |

| homeoffice が B の inventory の REST API を呼んでいた (在庫の参照と補充) | 参照は在庫のデータプロダクトから読む。補充は依頼トピック `request-parts-restock` / `request-inventory-restock` に書き、C から B に複製して inventory が受ける ([設計](inventory-dataproduct-design.md)) | 2026-12-26 に反映済み。機体の補充の依頼が B で処理され、画面の値に反映されることを確認した。部品の補充は、実機では流していない |

書き込んでいたイベントは `ORDER_PLACED` で、qdca10 / qdca10pro はこのトピックを読まないため、再試行は製造に届いていなかったと考えられます (コードからの判断で、実機では確かめていません)。

工場の流れの `request-` / `response-` トピックは、ドメインをまたぐ指示と返事です。これを「生トピックの購読」に含めるかは、原則では決めていません。

## 原則2: メタデータの一元管理

| メタデータ | 今の場所 |
|---|---|
| スキーマ | Apicurio Registry |
| 契約の検査 | datamesh-dataproducts の `tests/` |
| 接続の宣言 | datamesh-console の `products.json` |
| 用語、カタログ | OpenMetadata |

工場の契約は、OpenMetadata に取り込めていません。

## 原則3: AI エージェントによる管理

- DH で watcher が15分ごとに動いています。
- 工場の用語とデータプロダクトの登録は、`openmetadata-register-*.py` を使います。
- KPI (登録のリードタイム、カタログ充足率など) の測定結果は、確認していません。

## 原則4: Gateway 経由のアクセス

| 項目 | 状況 |
|---|---|
| Connectivity Link | DH に Operator はあるが、Gateway、AuthPolicy、HTTPRoute は無い ([設計案](gateway-design.md)) |
| 構築 | `droneshop.sh up` に、Gateway を作るステージが無い |
| 認可 | OPA は使っていない。agent 内のポリシー (`agent/orchestrator/policy.py`) で判定 |
| 認証 | 有効 (`AUTH_ENFORCE=true`)。接続は Route から直接 |
| レート制限 | ユーザー単位の制限は、RHCL の不具合で未解決 (quarkusdroneshop-ansible の `docs/connectivity-link.md`) |

## 直す順番の案

1. 原則4: Gateway の構築を `up` に入れる。または、原則の文を実態 (agent 内で認可) に合わせる。
2. 原則1: web の `rewards` の購読をなくす。
3. 原則2: OpenMetadata に契約を取り込む。
