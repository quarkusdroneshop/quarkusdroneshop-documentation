# 作業ログ: A/B/C/DH クラスターの障害対応・運用画面・OpenShift AI 入れ直し (2026-12-08 〜 2026-12-15)

対象: 4 クラスター (A / B / C / DH) と、関連するアプリ・基盤の、この 1 週間の変更。障害の調査と復旧、運用画面 (OpsManager) と AI チャットの拡張、DH クラスターの OpenShift AI 2.25 → 3.5 の入れ直しを、原因・修正・検証の順にまとめる。変更の網羅的な一覧 (領域別、リポジトリ別、コミット表) は [changes/2026-12-08_15/README.md](changes/2026-12-08_15/README.md) を参照。

時刻は、クラスターの表示が UTC、日本時間は UTC+9。秘密情報 (パスワード・トークン) は、この文書に含めない。

## 1. 前提: クラスター構成と、この週の環境の入れ替え

- A (sandbox3948)、B (sandbox136)、C (sandbox417) は OpenShift 4.21.44、DH (sandbox213) は 4.22.24。いずれも 1 ノード。
- 12/08 に、サンドボックスが新しい環境に切り替わり、クラスターのドメインを、各リポジトリで更新した (ansible、skeleton、test-report プラグイン、tekton など)。プラグインは、ドメインを app-config から読む形に変更し、ハードコードをやめた。
- OpenShift 4.22 では Kafka (Strimzi) が NotReady になるため、A / B / C は 4.21 で作り、DH のみ 4.22 とした。

## 2. PostgreSQL (PGO) の同時停止と、自動復旧の追加

### 2.1 事象

- 12/12 18:45 UTC に、A / B / C の 3 サイトで、Postgres の Pod が同時に止まった。StatefulSet が 0/1 のまま作成に失敗した (`fsGroup: 26`、seccomp が SCC に拒否される)。Skupper の postgres コネクタ (`role=master` セレクタ) が対象を失い、サイト間の接続も影響を受けた。
- 12/14 21:19 UTC のノード再起動のあとにも、同じ症状が出た。

### 2.2 原因

- Crunchy PGO は、起動時に OpenShift かどうかを判定する。再起動の直後に誤判定 (`openshift=false`) すると、OpenShift では拒否される `fsGroup: 26` 入りの雛形に切り替わる。

### 2.3 修正

- `pgo` を再起動 (`oc rollout restart deploy/pgo`) して復旧した。
- 再発の備えとして、`droneshopdb-watchdog` (CronJob) を改修した: Pod が Ready にならない状態を検知し、**2 回続けて、原因が `fsGroup` または `openshift=false` のときだけ** `pgo` を再起動する (30 分のクールダウン、状態は ConfigMap)。
- Skupper の postgres コネクタは、primary の Pod だけを対象にするセレクタに変更した (12/12)。

### 2.4 検証

- 12/14 の再起動後は、`pgo` の再起動で、A=3 / B=5 / C=13 テーブルが戻ることを確認した。
- watchdog の `pgo` 再起動の分岐は、**実クラスターでは未試験** (4 章)。

## 3. Debezium (inventory outbox) の FAILED と、論理スロットの永続化

### 3.1 事象

- B の KafkaConnector `inventory-outbox-connector` (v5) が、スロットの喪失と LSN の不整合で FAILED になった。

### 3.2 原因

- Patroni に登録していない論理レプリケーションスロットは、DB の再起動で消える。スロットが消えると、コネクタは、続きから読めなくなる。

### 3.3 修正

- コネクタを **v6** (`inventory-outbox-connector-v6`、スロット `inventory_outbox_slot_v6`) に更新した。
- スロットを Patroni の永続スロット (`spec.patroni.dynamicConfiguration.slots`) に登録した。ansible に `postgres_logical_slots` を追加し、既定で、このスロットを渡す (渡し忘れで設定が消えるのを防ぐ)。
- 参考: Debezium のコネクタ設定の `database.password` は、CR に平文で入る。画面や文書には、許可したキーだけを出す。

### 3.4 検証

- コネクタが RUNNING に戻り、outbox のテーブルを読むことを確認した。
- スロットがなかった期間 (12/14 21:45 UTC 以降) の変更は、取りこぼした可能性がある (outbox は、9 行だった)。

## 4. 未解決・未試験

- watchdog の `pgo` 再起動の分岐は、実クラスターで、試験していない (承認を取って行う)。
- Debezium のスロットなしの期間の取りこぼしの確認。
- C サイトで、`itemSalesTotalsByDate` が "System error" のまま。`homeoffice-ui-2/-3/-4` の古いビルドが Error のまま。
- homecustomer-ui の、C サイトへの反映と、Developer Hub への登録 (リポジトリ・パイプライン・取得対象のコミットのみ済み。クラスターへの適用は、未実施)。
- Qwen4 (GPU) の LLMInferenceService への移行 (7.4)。
- Lakekeeper の実ディスク使用量 (`pg_database_size`) の表示。

## 5. OpsManager の拡張と、AI チャットの運用への対応

### 5.1 OpsManager (基盤の稼働状況)

- 12/13 に、Kafka (トピック、ブローカーの CPU・メモリ・ディスク、コンシューマーのラグ、オフセット)、Apicurio、Flink (ジョブ状態、構成図、TaskManager)、Lakekeeper、MinIO、Trino、Skupper の表示を、ポップアップ・詳細ブロックとして追加した。
- 12/14〜12/15 に、Debezium、PostgreSQL (状態、テーブル一覧、先頭 20 行。個人情報に当たる列は隠す)、Lakekeeper の CPU・メモリ・ディスク、Iceberg ノードの詳細 (Lakekeeper のテーブル情報)、Trino の状態とヒープ・CPU の履歴グラフ (30 秒おき、3 時間) を追加した。
- Debezium・PostgreSQL・Lakekeeper の値は、watcher (CronJob、15 分おき) が集めて Console に送る。Kafka・Flink・Trino は、Console が直接取得する。そのため、画面の値の鮮度が、項目によって違う。

### 5.2 AI チャットが「運用上の問題」に答えられなかった問題

- 事象: 「現在運用上問題となっている箇所はあるか？」に、「どのテーブル／トピックですか？」と聞き返すだけの、一般的な返事になった。
- 修正: Console に `/api/ops-summary` を追加 (基盤・Flink・出力トピックの鮮度・スキーマ・Debezium・PostgreSQL・承認待ちを、問題のある箇所に絞って返す)。AI Agent Platform に、ツール `get_ops_status`、運用エージェントのプロンプト、ルーター (運用の質問を operations に振り分ける) を追加した。
- ハマりどころ: orchestrator の Deployment は、イメージのタグが `:dev` で固定。ビルドしても、Pod が入れ替わらず、古いコードのままだった。`oc rollout restart deploy/ai-agent-orchestrator` が、必要。
- 検証: Pod 内で、質問が operations に分類されること、orchestrator から Console の `/api/ops-summary` が 200 を返すことを確認した (異常 0 件、注意 13 件)。

### 5.3 OpsManager から AI チャット

- 最初は、リンクで Console のチャット画面へ移動する形にしたが、「メニューは OpsManager のまま、本文だけ共通にしたい」との要望があり、チャットと認証のコードを、共通のファイル (`static/chat.js`、`static/auth.js`) に切り出して、OpsManager の中に表示する形にした。
- 検証: ローカルで、チャットが OpsManager のメニューを保ったまま表示され、Console 側のチャット・商品画面も、従来どおり動くことを確認した。DH への反映後に、利用者が動作を確認した。
- 未確認: ローカルでの実際の送信と LLM の返事、Keycloak のログイン後の戻り先 (`/opsmanager#chat`)。

## 6. Developer Hub (RHDH 2.1) への切り替え

- ワークスペースを RHDH 2.1 (Backstage 1.54.9) へ移行し、切り替えとロールバックの runbook を残した (12/10〜12/11)。
- プラグインは、OCI パッケージに切り替え、フロントエンドは新しい形式で再梱包した。menu-links、coding-spec-field、新フロントエンドシステム対応の test-report・data-catalog を追加した。
- dynamic-plugins の integrity は、再ビルドのたびに変わる。`update-plugin-21` で更新する。旧 `update-plugin` には、2.1 での停止ガードを入れた。
- 注意: ConfigMap の適用は `*-2.1.yaml`。無印のファイルは 1.10 用で、適用すると OIDC が消え、ログインできなくなる。

## 7. AI Agent Platform と OpenShift AI

### 7.1 エージェントとガードレール

- governance / workflow / coding / planning / validation / operations のエージェントを追加し、入出力のガードレール、レート・コスト制限、ツール認可、監査ログ (永続化)、`/ws/chat` の認証を追加した。外部 LLM に送る前の検査と監査は、ADR-0007。

### 7.2 Coding Agent

- clone / push / PR / 初期 PR のマージ、PR 前の Maven テストの通過の要求。既定は、クラスター内の Qwen4。必要に応じて、外部の Claude (Sonnet) も使える (ADR-0006 の例外)。
- 小型モデル (Gemma 4 E2B) での評価は、見送りとした。Qwen 系で、再評価する方針。

### 7.3 GPU ツール

- チャットから、GPU の状態確認・確保・延長・停止ができる。容量が不足したときは、待って再試行し、確保先を `g6e.12xlarge → g6e.24xlarge → p4d.24xlarge` の順に広げる。
- Qwen3 と GPU 1 枚の構成は廃止した。GPU ノードは、いま 0 台。

### 7.4 OpenShift AI を 2.25.8 から 3.5.6 へ入れ直した (12/15)

- 背景: RHOAI の 2.x は古く、3.x に上げたい。AI チャットなどのモデルを、OpenShift AI 上で動かしたい。
- 調査: 2.25 から 3.x への直接の更新は、3.3.2 以降と 3.5 のみ。3.5 には、2.25.10 以上が要るが、カタログの最新は 2.25.8 だった。利用中のデータ (ノートブック・プロジェクト) は、0 件だった。そのため、**2.25 を撤去して、3.5 を新規に導入**する方針とした。
- 実施:
  1. 設定の退避 (Secret を含めない)。
  2. 撤去: DataScienceCluster、DSCInitialization、Subscription、CSV、ネームスペース 4 つ、CRD 23 個、残っていた Webhook (`failurePolicy: Fail` で、残すと、新しい操作を止めるため)。
  3. 導入: Subscription (チャンネル `stable-3.5`、更新承認は手動)、DataScienceCluster (`v2`、`dashboard` と `kserve` のみ Managed)。
- 検証: オペレーターのバージョンは 3.5.6、DSC は Ready。Authorino・Connectivity Link・cert-manager は、そのまま残っている。`llama-gemma4-e2b` は、作業中も 1/1 で動き続けた。
- Gemma の KServe への移行の試験は、**不採用**にした。
  - KServe の InferenceService には、認証の付き添い (kube-rbac-proxy、8443) が入る。`security.opendatahub.io/enable-auth: "false"` は、LLMInferenceService でのみ文書化されており、InferenceService では効かなかった。
  - orchestrator の NetworkPolicy が、Pod のラベルごとに、送信先を許可する形で、新しい Pod への通信が止まった。
  - 結論: `llama-gemma4-e2b` は、普通の Deployment のまま。試験用の InferenceService は、削除した。
- 次: Qwen4 を LLMInferenceService へ載せる (GPU の確保が前提。Console の GPU 制御 `GPU_TARGETS` の対応も要る)。
- 注意: 導入ガイドは OpenShift 4.19〜4.20 と書くが、対応構成の記事は 4.22 を含む。DH は 4.22.24 で、いまは、問題なく動いている。
- 詳細: `datamesh-ai-agent-platform` の `docs/operations/rhoai-3.5-migration-plan.md`。

## 8. アプリとデータプロダクト

- Quarkus 4.0.1 / UBI 10 / Java 25 へ更新 (counter、inventory、qdca10、qdca10pro、homeoffice、web、skeleton)。Dockerfile は、fast-jar に対応。
- Assembly Order Work: `orders-in` を受けて QDCA へ振り分ける Flink ジョブに変更 (12/09)。qdca10 / qdca10pro は、購読先を `dataproduct-assembly-dispatch` に切り替え、`ORDERS_IN_REGISTRY_URL` を追加した。
- Iceberg への書き込みを、`order-events` / `component-stock` に追加。Iceberg に書くジョブは、チェックポイントを有効にした。
- homeoffice: 失敗した注文の DLQ トピック、GraphQL / Customer360、OpenAPI、読めない Avro は警告して読み飛ばす。分析コンシューマーは `commit-strategy=ignore` にし、Pod ごとの古いグループが残らないようにした。
- web: UI の再設計、リワードのページ、`REWARD_HEALTH_URL` (reward が動いている間だけ表示)、OpenAPI。
- homecustomer-ui (新規): 12/14 に、リポジトリ・`catalog-info.yaml`・TechDocs・パイプライン・ArgoCD Application を作成。

## 関連リンク

- [変更の網羅的な一覧](changes/2026-12-08_15/README.md) — 領域別のまとめと、リポジトリごとの記録 15 本
- `quarkusdroneshop-ansible` の runbook — `droneshop.sh`、RHDH 2.1 の切り替えとロールバック、PGO の再起動
- `datamesh-ai-agent-platform` の `docs/operations/rhoai-3.5-migration-plan.md` — OpenShift AI の入れ直しの記録
- `datamesh-ai-agent-platform` の `docs/adr/` の ADR-0006 (外部 LLM API の例外)、ADR-0007 (外部 LLM に送る前の検査と監査)
