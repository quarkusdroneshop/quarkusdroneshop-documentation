# 棚卸し: 現在の A/B/C/DH と、再構築コードとの差 (2026-12-15)

目的: 新しいクラスターで「1 コマンドで今の構成に戻す」ために、現状 (読み取りのみで取得) と、`quarkusdroneshop-ansible` のコードが作るものとの差を洗い出す。
範囲: オペレーター、ネームスペース、Secret の名前とキー名。**Secret の値は、取得していない**。

> 突き合わせは、リソース名の文字列が、コードに書かれているかどうかの検索による。コードが、名前を動的に組み立てる場合や、オペレーターが、実行時に作るものは、「コードにない」と出るので、人の目で分類した。Deployment、ConfigMap、RBAC、CR の中身までの比較は、まだしていない。

## 1. 現状 (取得できたもの)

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

## 2. コードにあるもの / ないもの

### 2.1 オペレーター

- コードにあるのを確認: amq-streams、amq-streams-console、crunchy-postgres、flink-kubernetes、gpu-operator、nfd、pipelines、rhbk、rhcl、rhdh、rhods、service-registry、skupper。
- 名前の検索では見つからなかったもの: **cert-manager** (`openshift-cert-manager-operator`)、**openshift-gitops**、authorino、dns-operator、limitador。
  - authorino / dns / limitador は、rhcl (Connectivity Link) が、依存として入れる可能性が高い。要確認。
  - cert-manager と openshift-gitops は、全クラスターにあるが、このリポジトリでは、入れていない。**クラスターの作成側 (RHPDS など) が入れている可能性**があり、新しいクラスターにも、同じものが付いてくるかを、確認する必要がある。

### 2.2 ネームスペース

- コードにない: `cert-manager-operator`、`redhat-ods-monitoring` (後者は、RHOAI のオペレーターが作る)。

### 2.3 Secret の分類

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

## 3. コードにないリソース (Secret 以外で、気づいたもの)

- **GPU の MachineSet**: `gpu-machinesets.sh` で作る (コードあり)。ただし、現在、`ocp-bxfrr-gpu-us-east-2a-p4d` が `replicas: 1` で、Machine が **Provisioning (p4d.24xlarge)** になっている。誰が要求したかは、不明 (Console の GPU 制御、チャット、watcher のいずれか)。費用が大きいので、**この確認は、別途、お願いしたい** (私は、触っていない)。
- Keycloak: レルムは `keycloak-sso-realm` Secret (インポート) で作る。クライアントの追加分 (chat-ui、trino など) と、ユーザーが、コードに入っているかは、未確認。
- OpenMetadata のデータ (テスト、データ契約、パイプライン、タグ)、Lakekeeper の warehouse、Trino のカタログ設定、Flink のジョブ、Debezium のコネクタ (v6)、Skupper のリンクは、コードの有無を、まだ、突き合わせていない。
- OpenShift AI (3.5.6) は、手順書 (`rhoai-3.5-migration-plan.md`) はあるが、`droneshop.sh` の `up` のステージには、入っていない。

## 4. 結論 (この棚卸しでわかったこと)

1. オペレーター・ネームスペースは、大半が、コードにある。**cert-manager と openshift-gitops は、環境側が入れている前提**になっている。
2. Secret は、B (自動生成) が大半。**外から持ち込むしかないのは、`coding-github-token`、`anthropic-api-key`、Red Hat のプルシークレット、レジストリの認証、cert-manager 用の AWS / ZeroSSL の認証** (最後のものは、環境側)。
3. 作る手順が、リポジトリにない Secret が、6 種類ある (2.3 の C)。まず、これを、コードに入れる。
4. 比較できていないもの (Deployment、ConfigMap、RBAC、CR、Keycloak のクライアント、OpenMetadata、Lakekeeper、Flink、Debezium) が、残っている。

## 5. 次の作業 (案)

- (a) 2.3 の C の Secret を、コードに入れる (生成できるものは、自動生成。外部の値は、リポジトリの外のファイルから読む)。
- (b) リソース単位の差分: 各ネームスペースの Deployment・ConfigMap・RBAC・CR を、コードの出力と比べる。
- (c) OpenShift AI 3.5 を `up` のステージにする。
- (d) DH のデータ (OpenMetadata、RHDH、Keycloak、Console `/data`) の、エクスポートと復元。
- (e) 新しいクラスターで、`up` を通して検証する。
