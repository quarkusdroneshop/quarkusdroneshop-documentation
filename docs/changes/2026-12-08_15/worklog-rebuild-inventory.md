# 作業ログ: 再構築に向けた棚卸しと、通し検証の手順 (2026-12-15)

新しいクラスターで「1コマンドで今の構成に戻す」ための棚卸しの記録です。もとの3本 (通し検証の手順書、Secret・オペレーターの棚卸し、リソース単位の棚卸し) を1本にまとめました。

> 2026-12-15 時点の記録です。`up` のステージはその後増えています。現在の構築手順は [プロビジョニング方法](../../provisioning.md) を参照してください。

## まとめ

| 項目 | 2026-12-15 の結果 |
|---|---|
| オペレーター、ネームスペース | 大半がコードにある。cert-manager と openshift-gitops は環境側が入れる前提 |
| Secret | 大半は自動生成。作る手順がリポジトリに無いものが6種類あった |
| リソース | 名前の上では大半がコードにある。Keycloak の DB、Console の Skupper / Trino 連携、RHDH の NetworkPolicy がずれていた |
| 対応した内容 | `gitops` ステージの追加、対話が残る2か所の修正、Keycloak の DB と Console の設定のコード化、NetworkPolicy の追加 |
| 未対応 | 中身 (spec) の比較、不要な可能性があるリソースの整理、新しいクラスターでの通し検証 |

## 1. Secret・オペレーター・ネームスペースの棚卸し

目的: 新しいクラスターで「1 コマンドで今の構成に戻す」ために、現状 (読み取りのみで取得) と、`quarkusdroneshop-ansible` のコードが作るものとの差を洗い出す。
範囲: オペレーター、ネームスペース、Secret の名前とキー名。**Secret の値は、取得していない**。

> 突き合わせは、リソース名の文字列が、コードに書かれているかどうかの検索による。コードが、名前を動的に組み立てる場合や、オペレーターが、実行時に作るものは、「コードにない」と出るので、人の目で分類した。Deployment、ConfigMap、RBAC、CR の中身までの比較は、まだしていない。

### 1. 現状 (取得できたもの)

| クラスター | ネームスペース (OpenShift 標準を除く) | オペレーター (Subscription) |
|---|---|---|
| A | cert-manager、cert-manager-operator、keycloak、quarkusdroneshop-cicd、quarkusdroneshop-demo | cert-manager、rhbk、flink-kubernetes、pipelines、skupper、amq-streams、amq-streams-console、service-registry (apicurio)、crunchy-postgres |
| B | A と同じ 5 つ | A と同じ 9 つ |
| C | A と同じ 5 つ + ai-agent-platform | A と同じ 9 つ |
| DH | ai-agent-cicd、ai-agent-platform、ai-model-serving、cert-manager、cert-manager-operator、connectivitylink、datamesh-console、keycloak、nvidia-gpu-operator、openmetadata、quarkusdroneshop-rhdh、redhat-ods-*、rhdh-operator | cert-manager、rhbk、gpu-operator、openshift-gitops、nfd、amq-streams、authorino、crunchy-postgres、dns-operator、limitador、pipelines、rhcl、skupper、rhods (3.5)、rhdh |

- DH の Argo CD アプリケーション: `ai-agent-dev`、`datamesh-console` (どちらも `openshift-gitops`)。
- 永続データ (PVC) の主なもの:
  - A/B/C: MinIO、PostgreSQL (`droneshopdb`)、Lakekeeper の PostgreSQL。
  - DH: Keycloak の PostgreSQL、OpenMetadata の MySQL と OpenSearch、RHDH の PostgreSQL、Console の `/data`、AI Agent の PostgreSQL と監査ログ、モデルの保存先 (`model-storage*`)。

### 2. コードにあるもの / ないもの

#### 2.1 オペレーター

- コードにあるのを確認: amq-streams、amq-streams-console、crunchy-postgres、flink-kubernetes、gpu-operator、nfd、pipelines、rhbk、rhcl、rhdh、rhods、service-registry、skupper。
- 名前の検索では見つからなかったもの: **cert-manager** (`openshift-cert-manager-operator`)、**openshift-gitops**、authorino、dns-operator、limitador。
  - authorino / dns / limitador は、rhcl (Connectivity Link) が、依存として入れる可能性が高い。要確認。
  - cert-manager と openshift-gitops は、全クラスターにあるが、このリポジトリでは、入れていない。**クラスターの作成側 (RHPDS など) が入れている可能性**があり、新しいクラスターにも、同じものが付いてくるかを、確認する必要がある。

#### 2.2 ネームスペース

- コードにない: `cert-manager-operator`、`redhat-ods-monitoring` (後者は、RHOAI のオペレーターが作る)。

#### 2.3 Secret の分類

**A. コードが作っている (確認できた)**
`dataproducts-flink-auth`、`dataproducts-minio-auth`、`trino-oidc`、`keycloak-initial-admin` (参照)、`quarkusdroneshop-user`、`internal-registry-credentials`、`redhat-pull-secret`、`backstage-psql-secret-developer-hub`、`secrets-rhdh`、`datamesh-console-apps`、`datamesh-console-om`、`llm-api-key`、`agent-db-secret`、`agent-gateway-tls`、`ai-agent-console-token`、`openmetadata-secret`、`postgresql-secret`、`mysql` / `mysql-secrets`。

**B. オペレーター・Helm・実行時に自動で作られる (コードに書かなくてよい)**
PGO の証明書 (`droneshopdb-*`)、Strimzi の証明書 (`shop-cluster-*`)、Skupper の TLS (`skupper-*`)、Helm の履歴 (`sh.helm.release.*`)、`keycloak-tls`、`keycloak-pgsql-user`、`lakekeeper-lakekeeper-pg`、`dataproducts-lakekeeper-*`、`shop-console-console-secret`、OpenMetadata の `openmetadata-*-secret` と `om-secret-*` (OpenMetadata が、パイプラインごとに作る)、RHOAI の `*-tls`・`kserve-webhook-server-secret`・`ray-ca-tls`・`odh-segment-key`、cert-manager の `*-ca`。

**C. 作った手順が、リポジトリに見つからない (要対応)**

| Secret | 場所 | 状況 |
|---|---|---|
| `coding-github-token` | DH `ai-agent-platform` | 参照は `datamesh-ai-agent-platform` の Deployment にあるが、作る手順が見つからない。外部の値 (GitHub のトークン) |
| `anthropic-api-key` | DH `ai-agent-platform` | どのリポジトリにも、名前が出てこない。外部の値 |
| `approval-flow-endpoint` | A/B/C `quarkusdroneshop-cicd` | `tekton-pipelines` が参照するが、作る手順が見つからない。URL とトークン。トークンは、DH 側で作れる可能性が高い |
| `datamesh-console-kafka`、`datamesh-console-trino-auth` | DH `datamesh-console` | どこにも名前が出てこない。手で作られた可能性が高い |
| `asite/bsite/csite-mm2-pause-token`、`-k8s-view-token`、`-db-reader-token` | DH `ai-agent-platform` | `aiagent.sh mm2-tokens` (対話入力) と、`datamesh-ai-agent-platform/scripts/provision-site-*-tokens.sh` が作る。ansible の `up` からは、完全には呼ばれていない。**サービスアカウントのトークンなので、自動化できる** |
| `backstage-files-developer-hub-dynamic-plugins-npmrc` | DH `quarkusdroneshop-rhdh` | 名前の検索では見つからない。RHDH のデプロイが作る可能性がある。要確認 |
| `cert-manager-aws-creds`、`cert-manager-zerossl-creds`、`zerossl-prod`、`cluster-issuer-acme-production-fallback` と ClusterIssuer 2 つ (`letsencrypt-production-aws-fallback`、`zerossl-production-aws`) | 全クラスターの `cert-manager` | コードにない。作成から約 6 日 20 時間で、**クラスターの作成側が入れたもの**とみられる。新しいクラスターにも付いてくるかは、要確認 |

### 3. コードにないリソース (Secret 以外で、気づいたもの)

- **GPU の MachineSet**: `gpu-machinesets.sh` で作る (コードあり)。ただし、現在、`ocp-bxfrr-gpu-us-east-2a-p4d` が `replicas: 1` で、Machine が **Provisioning (p4d.24xlarge)** になっている。誰が要求したかは、不明 (Console の GPU 制御、チャット、watcher のいずれか)。費用が大きいので、**この確認は、別途、お願いしたい** (私は、触っていない)。
- Keycloak: レルムは `keycloak-sso-realm` Secret (インポート) で作る。クライアントの追加分 (chat-ui、trino など) と、ユーザーが、コードに入っているかは、未確認。
- OpenMetadata のデータ (テスト、データ契約、パイプライン、タグ)、Lakekeeper の warehouse、Trino のカタログ設定、Flink のジョブ、Debezium のコネクタ (v6)、Skupper のリンクは、コードの有無を、まだ、突き合わせていない。
- OpenShift AI (3.5.6) は、手順書 (`rhoai-3.5-migration-plan.md`) はあるが、`droneshop.sh` の `up` のステージには、入っていない。

### 4. 結論 (この棚卸しでわかったこと)

1. オペレーター・ネームスペースは、大半が、コードにある。**cert-manager と openshift-gitops は、環境側が入れている前提**になっている。
2. Secret は、B (自動生成) が大半。**外から持ち込むしかないのは、`coding-github-token`、`anthropic-api-key`、Red Hat のプルシークレット、レジストリの認証、cert-manager 用の AWS / ZeroSSL の認証** (最後のものは、環境側)。
3. 作る手順が、リポジトリにない Secret が、6 種類ある (2.3 の C)。まず、これを、コードに入れる。
4. 比較できていないもの (Deployment、ConfigMap、RBAC、CR、Keycloak のクライアント、OpenMetadata、Lakekeeper、Flink、Debezium) が、残っている。

### 5. 次の作業 (案)

- (a) 2.3 の C の Secret を、コードに入れる (生成できるものは、自動生成。外部の値は、リポジトリの外のファイルから読む)。
- (b) リソース単位の差分: 各ネームスペースの Deployment・ConfigMap・RBAC・CR を、コードの出力と比べる。
- (c) OpenShift AI 3.5 を `up` のステージにする。
- (d) DH のデータ (OpenMetadata、RHDH、Keycloak、Console `/data`) の、エクスポートと復元。
- (e) 新しいクラスターで、`up` を通して検証する。

## 2. リソース単位の棚卸し

1章の続き。A/B/C/DH の、Deployment・StatefulSet・CronJob・Service・Route・ConfigMap・Role・RoleBinding・NetworkPolicy・PVC・主なカスタムリソースを、読み取りだけで取得し、コードにあるかを調べた。

### 方法と限界

- 取得: 各ネームスペースのリソースを JSON で取得 (変更なし、Secret は対象外)。オペレーターが所有するもの (ownerReference あり) と、OpenShift 標準のものは、除いた。
- 突き合わせ: **リソースの名前が、コードにあるか** (ansible、ai-agent-platform、console、tekton、dataproducts、skeleton。ドキュメントは除く)。
- 限界:
  - 名前の一致であり、**中身 (Deployment の仕様、ConfigMap の内容、CR の spec) の一致は、まだ比べていない**。
  - コードが名前を動的に組み立てるものは、「ない」と出るので、人の目で分類した。
  - 取得した数: A/B/C で 186 個、DH で 149 個 (どちらもオペレーター所有を除く)。

### 結果

#### 1. 問題なし (コードが、動的に作る)

| リソース | 作るもの |
|---|---|
| `droneshopdb-*-anyuid` の RoleBinding (A/B/C) | `tasks/crunchy-operator-install.yml` (`{{ item }}`) |
| `*-test-report` の Deployment・Service・Route・ConfigMap (A/B/C の `quarkusdroneshop-cicd`) | Tekton の `publish-test-report` タスク |
| `datamesh-watcher-gpu`、`-gpu-az`、`-nodes-read` の Role・RoleBinding・ClusterRole (DH) | `script/aiagent-watcher.sh` (`${NAME}-…`) |
| `ai-agent-api-egress` の NetworkPolicy (DH) | `script/refresh-api-egress.sh` |
| GPU の MachineSet (DH) | `script/gpu-machinesets.sh` |
| **Console の Deployment の環境変数が、リポジトリの `deploy/deployment.yaml` と違うこと** | **ずれではない**: Argo CD の `ignoreDifferences` で `env` を除外し、`script/datamesh-console.sh` が環境ごとに設定する設計 (Argo CD は、Synced / Healthy) |

#### 2. 環境側・オペレーター側が作る (対象外)

ClusterIssuer 2 つ (cert-manager)、各オペレーターの ClusterRole・ClusterRoleBinding、streamshub の `shop-console-*`、RHDH オペレーターの `backstage-netpol-*`・`rhdh-*` の Role、Argo CD の Role (`openshift-gitops-argocd-*`)、Connectivity Link の `istio-ca-crl`、OpenShift AI の `odh-*` の ConfigMap。

#### 3. コードにない (要対応)

| # | リソース | 場所 | 内容と影響 |
|---|---|---|---|
| 1 | **Keycloak の DB** (`keycloak-pgsql` の Deployment・Service・PVC と、Secret `keycloak-pgsql-user`) | A/B/C/DH の `keycloak` | **コードは、Crunchy の PostgresCluster `keycloakdb` を作る前提** (`developer-hub.sh`、`openshift/keycloak-db.yaml`)。実際の Keycloak (CR の `db.host`) は、`keycloak-pgsql` (`postgresql-16` のイメージ。12/08 05:02 UTC 作成) を使っている。`keycloak` に PostgresCluster は、ない。**新しいクラスターで `up` を通すと、実際とは違う構成になる** |
| 2 | Console の環境変数 6 個: `SKUPPER_NAMESPACE`、`SKUPPER_SITE`、`SKUPPER_UI_URL`、`TRINO_TOKEN_URL`、`TRINO_CLIENT_ID`、`TRINO_CLIENT_SECRET` | DH の `datamesh-console` | `datamesh-console.sh` に名前がなく、手で設定されている。**作り直すと、OpsManager の Skupper と Trino の表示が、壊れる** |
| 3 | Role・RoleBinding `datamesh-console-skupper-read` | DH の `quarkusdroneshop-rhdh` | Console が Skupper を読む権限。手で作られていて、コードにない (上の 2 と、対) |
| 4 | NetworkPolicy `ai-agent-k8s-api-egress` | DH の `ai-agent-platform` | 12/13 に作成。コードにあるのは `ai-agent-api-egress` (12/11)。**役割が重なる、旧い・手作りの可能性**。どちらが必要か、要確認 |
| 5 | NetworkPolicy `allow-backstage-to-plugin-proxy` | DH の `quarkusdroneshop-rhdh` | RHDH から、プラグインのサーバーへの通信の許可。コードにない (12/10 作成) |
| 6 | Pipeline `chat-ui-build-pipeline` | DH の `ai-agent-cicd` | 廃止した chat-ui のもの。**削除の候補** |
| 7 | ConfigMap `dataproducts-*-job-sql`、`dataproducts-flink-cluster-config-map` | A/B/C の `quarkusdroneshop-demo` | Flink のジョブの SQL。名前が、コードに見つからない。ジョブの投入の仕組みが、動的に作ると思われるが、**未確認** |
| 8 | PVC `model-storage-qwen4-2a`、`-2c` | DH の `ai-model-serving` | `-2a` / `-2c` の名前は、コードに見つからない (`vllm-qwen4-35b-a3b.yaml` に、近い名前はある)。**未確認** |

### 結論

1. 名前の上では、大半が、コードにある。ただし、名前の一致であり、**中身の一致は、まだ分からない**。
2. **再構築で、実際と違う、または壊れるもの**は、#1 (Keycloak の DB)、#2・#3 (Console の Skupper と Trino の連携)、#5 (RHDH の通信)。
3. 削除の候補は、#6 と、#4 の片方。

### 次の作業 (案)

- #1: どちらを正とするか決める。実際の `keycloak-pgsql` を、コードにするか (簡単で、実績がある)、コードの Crunchy `keycloakdb` に、実際を寄せるか。
- #2・#3: `datamesh-console.sh` に、6 個の環境変数 (`TRINO_*` は A/B/C の Keycloak から、`SKUPPER_*` は Skupper の Route から導出) と、`datamesh-console-skupper-read` を足す。`TRINO_CLIENT_SECRET` は、`secrets.sh` が作る `datamesh-console-trino-auth` から読む。
- #5: RHDH のデプロイの手順に、NetworkPolicy を足す。
- #4・#6: 不要なら、削除 (承認が要る)。
- #7・#8: 作り方の確認。
- 中身の比較 (Deployment・ConfigMap・CR の spec) は、手で作られた疑いのあるものから、順に行う。

### 対応状況 (2026-12-15)

Keycloak の DB は、実際の `keycloak-pgsql` を正とした (案 A)。次を、`quarkusdroneshop-ansible` に取り込んだ。

| # | 対応 | 検証 |
|---|---|---|
| 1 | `openshift/keycloak-pgsql.yaml` (PVC・Deployment・Service) を追加。`developer-hub.sh` の `keycloak()` が、Secret `keycloak-pgsql-user` を (無いときだけ) 乱数で作り、これを適用。`keycloak-cr.yaml` の DB の接続先を `keycloak-pgsql` に変更。Crunchy の `keycloak-db.yaml` は、旧案として残す | A/B/C/DH の実際の Deployment・Service・PVC と、イメージ・環境変数・資源・プローブ・ボリュームが一致 |
| 2 | `datamesh-console.sh` が、`SKUPPER_NAMESPACE`・`SKUPPER_SITE`・`SKUPPER_UI_URL`・`TRINO_TOKEN_URL`・`TRINO_CLIENT_ID` を検出して設定。`TRINO_CLIENT_SECRET` は、Secret `datamesh-console-trino-auth` から読む。`secrets.sh` は、この Secret を作ったら、Console を再起動する | 検出した値が、実際の値と完全に一致 |
| 3 | `datamesh-console.sh` が、Role・RoleBinding `datamesh-console-skupper-read` を作る | 実際の Role の内容 (`skupper.io/sites: get`) と同じ |
| 5 | `openshift/plugin-server.yaml` に、NetworkPolicy `allow-backstage-to-plugin-proxy` を追加 | 実際の spec と同じ内容 |

未対応: #4 (NetworkPolicy `ai-agent-k8s-api-egress`)、#6 (`chat-ui-build-pipeline` の削除)、#7・#8 (作り方の確認)、中身の比較。新しいクラスターでの通しの検証 (棚卸しの (e)) は、未実施。

## 3. 通し検証の手順と、事前に見つけた穴

作成日: 2026-12-15。コードを読んだだけで、実クラスターには何もしていない。

### 1. 前提

- 検証は、**新しいサンドボックス (A/B/C/DH の 4 つ、または DH だけ)** に対して行う。いまの稼働中のクラスターには、実行しない。
- 入口は `quarkusdroneshop-ansible/droneshop.sh up`。ステージは `PLAN_UP="login rhdh-setup keycloak platform skupper-issue skupper-link skupper-dh config cicd dataproducts rhdh-deploy openmetadata console aiagent secrets"`。
- 先に、`./droneshop.sh up --dry-run` で、実行順だけ確認できる。

### 2. 必要な入力 (人が用意するもの)

| 入力 | 置き場所 | 備考 |
|---|---|---|
| 各クラスターの API URL とトークン (またはユーザー/パスワード) | `clusters.env` | トークンは 24 時間で切れる。ご自身で入れる |
| GitHub トークン | `clusters.env` の `GITHUB_TOKEN` または `gh auth` | 無いと `rhdh-deploy` で入力を求められる |
| `CODING_GITHUB_TOKEN`、`CODING_ANTHROPIC_KEY` | `.droneshop/secrets.env` | `secrets.sh` の外部 Secret。未設定だと、`check` が「未設定」と報告する |
| LLM | `LLM_API_BASE_URL` / `LLM_API_KEY`、または GPU (`ENABLE_VLLM`) | GPU は課金される。検証では `ENABLE_VLLM=0` を推奨 |

### 3. コードを読んで見つけた穴 (検証前に直すか、承知のうえで進める)

| # | 内容 | 影響 | 案 |
|---|---|---|---|
| 1 | **Argo CD の Application (`datamesh-console`、`ai-agent-dev`) を作る手順が `up` に無い** (YAML は、`datamesh-console/deploy/argocd/`、`datamesh-ai-agent-platform/deployment/argocd/` にある) | 新しい DH では、GitOps が無い。Console は `datamesh-console.sh` が直接作るので、動きはする | `up` に、Argo の Application を適用するステージを足す (OpenShift GitOps の導入も含む) |
| 2 | **OpenShift AI の導入が RHOAI 2.x の書き方** (`aiagent.sh` の DataScienceCluster)。実際は 3.5.6 | 新しい DH で、3.5 にならない。棚卸しの (c) | (c) で、3.5 のステージにする |
| 3 | **`droneshopdb` (Crunchy) と DB ウォッチドッグ、Debezium 用の論理スロットは、Ansible 側** (`tasks/`、`templates/`)。`droneshop.sh up` は、Ansible を呼ばない | A/B/C で、`up` だけでは、DB まわりが揃わない可能性。`platform` ステージ (`ocpdeploy.sh setup`) が、どこまで作るかは、未確認 | 検証で確認する。足りなければ、`platform` から Ansible を呼ぶ、または手順書に順序を書く |
| 4 | **対話が残る箇所**: `aiagent.sh` の PostgreSQL パスワード、OpenMetadata の JWT、vLLM の URL (自動取得できないとき)、サイトの API/ユーザー/パスワード (`mm2_tokens` の旧経路) | 無人で通らない場合がある | 3 つの入力は、環境変数 (`POSTGRESQL_PASSWORD`、`OPENMETADATA_JWT_TOKEN`、`LLM_API_BASE_URL`) で、事前に渡せる。`clusters.env.example` に、書いてある |
| 5 | Keycloak の管理者は、`keycloak-initial-admin` Secret から自動取得 | 問題なし | - |
| 6 | DH のデータ (OpenMetadata、RHDH のカタログ、Keycloak のユーザー、Console の `/data`) は、`up` では復元されない | `up` 後は、空の状態 | 棚卸しの (d) |
| 7 | GPU の MachineSet (`gpu-machinesets.sh`) は、`aiagent` の vLLM 経路でのみ作られる | `ENABLE_VLLM=0` なら、作られない | 検証では、0 にする |

### 4. 検証の手順 (提案)

1. 新しいサンドボックスを用意し、`clusters.env` にご自身で入力する (トークンは、チャットに貼らない)。
2. `./droneshop.sh doctor` → `./droneshop.sh up --dry-run` で、順序と入力の不足を確認する。
3. DH だけで、`SITES="DH"`、`ENABLE_VLLM=0` で、`up` を通す (A/B/C を作らずに、DH 側の穴 (#1、#2、#4) を確認できる)。
4. 通ったら、A/B/C を足して、`skupper-*`、`config`、`cicd`、`dataproducts` を確認する (#3 は、ここで分かる)。
5. `./droneshop.sh secrets check` で、Secret が揃ったか確認する。
6. 見つかった穴を、このファイルの表に足し、コードに戻す。

### 5. 安全上の注意

- 新しいサンドボックスでも、`up` は、Operator の導入やルート作成など、多くを書き込む。実行は、ご自身の明示の許可のうえで行う。
- 稼働中の A/B/C/DH には、`up` を実行しない (`cluster-guard` が、記録済みの API と違うクラスターへの実行を止める)。

### 6. 対応状況 (2026-12-15)

- **#1**: `script/gitops.sh` と、`up` の最後のステージ `gitops` (DH) を追加。OpenShift GitOps Operator が無ければ導入し、`datamesh-console` と `ai-agent-dev` の Application を、無いときだけ登録する (既にあれば変更しない)。`up --dry-run` で、ステージの順序を確認済み。実クラスターでの実行は、未検証 (新しいサンドボックスで確認する)。
- **#4**: `in_site` は、元から `ASSUME_YES=1` を渡しているため、PostgreSQL のパスワード (自動生成)、OpenMetadata の JWT (自動取得)、vLLM の URL は、無人で通る。残っていた 2 か所を直した: `developer-hub.sh` の GitHub トークン (未設定なら、入力を待たずに、理由を出して止まる)、`aiagent.sh` の MM2 トークンの対話経路 (無人のときは、飛ばして、`secrets apply` の案内を出す)。
