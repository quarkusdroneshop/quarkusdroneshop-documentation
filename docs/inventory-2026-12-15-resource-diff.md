# 棚卸し (b): リソース単位の、現状とコードとの差 (2026-12-15)

[棚卸し (Secret・オペレーター・ネームスペース)](inventory-2026-12-15-rebuild-gap.md) の続き。A/B/C/DH の、Deployment・StatefulSet・CronJob・Service・Route・ConfigMap・Role・RoleBinding・NetworkPolicy・PVC・主なカスタムリソースを、読み取りだけで取得し、コードにあるかを調べた。

## 方法と限界

- 取得: 各ネームスペースのリソースを JSON で取得 (変更なし、Secret は対象外)。オペレーターが所有するもの (ownerReference あり) と、OpenShift 標準のものは、除いた。
- 突き合わせ: **リソースの名前が、コードにあるか** (ansible、ai-agent-platform、console、tekton、dataproducts、skeleton。ドキュメントは除く)。
- 限界:
  - 名前の一致であり、**中身 (Deployment の仕様、ConfigMap の内容、CR の spec) の一致は、まだ比べていない**。
  - コードが名前を動的に組み立てるものは、「ない」と出るので、人の目で分類した。
  - 取得した数: A/B/C で 186 個、DH で 149 個 (どちらもオペレーター所有を除く)。

## 結果

### 1. 問題なし (コードが、動的に作る)

| リソース | 作るもの |
|---|---|
| `droneshopdb-*-anyuid` の RoleBinding (A/B/C) | `tasks/crunchy-operator-install.yml` (`{{ item }}`) |
| `*-test-report` の Deployment・Service・Route・ConfigMap (A/B/C の `quarkusdroneshop-cicd`) | Tekton の `publish-test-report` タスク |
| `datamesh-watcher-gpu`、`-gpu-az`、`-nodes-read` の Role・RoleBinding・ClusterRole (DH) | `script/aiagent-watcher.sh` (`${NAME}-…`) |
| `ai-agent-api-egress` の NetworkPolicy (DH) | `script/refresh-api-egress.sh` |
| GPU の MachineSet (DH) | `script/gpu-machinesets.sh` |
| **Console の Deployment の環境変数が、リポジトリの `deploy/deployment.yaml` と違うこと** | **ずれではない**: Argo CD の `ignoreDifferences` で `env` を除外し、`script/datamesh-console.sh` が環境ごとに設定する設計 (Argo CD は、Synced / Healthy) |

### 2. 環境側・オペレーター側が作る (対象外)

ClusterIssuer 2 つ (cert-manager)、各オペレーターの ClusterRole・ClusterRoleBinding、streamshub の `shop-console-*`、RHDH オペレーターの `backstage-netpol-*`・`rhdh-*` の Role、Argo CD の Role (`openshift-gitops-argocd-*`)、Connectivity Link の `istio-ca-crl`、OpenShift AI の `odh-*` の ConfigMap。

### 3. コードにない (要対応)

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

## 結論

1. 名前の上では、大半が、コードにある。ただし、名前の一致であり、**中身の一致は、まだ分からない**。
2. **再構築で、実際と違う、または壊れるもの**は、#1 (Keycloak の DB)、#2・#3 (Console の Skupper と Trino の連携)、#5 (RHDH の通信)。
3. 削除の候補は、#6 と、#4 の片方。

## 次の作業 (案)

- #1: どちらを正とするか決める。実際の `keycloak-pgsql` を、コードにするか (簡単で、実績がある)、コードの Crunchy `keycloakdb` に、実際を寄せるか。
- #2・#3: `datamesh-console.sh` に、6 個の環境変数 (`TRINO_*` は A/B/C の Keycloak から、`SKUPPER_*` は Skupper の Route から導出) と、`datamesh-console-skupper-read` を足す。`TRINO_CLIENT_SECRET` は、`secrets.sh` が作る `datamesh-console-trino-auth` から読む。
- #5: RHDH のデプロイの手順に、NetworkPolicy を足す。
- #4・#6: 不要なら、削除 (承認が要る)。
- #7・#8: 作り方の確認。
- 中身の比較 (Deployment・ConfigMap・CR の spec) は、手で作られた疑いのあるものから、順に行う。

## 対応状況 (2026-12-15)

Keycloak の DB は、実際の `keycloak-pgsql` を正とした (案 A)。次を、`quarkusdroneshop-ansible` に取り込んだ。

| # | 対応 | 検証 |
|---|---|---|
| 1 | `openshift/keycloak-pgsql.yaml` (PVC・Deployment・Service) を追加。`developer-hub.sh` の `keycloak()` が、Secret `keycloak-pgsql-user` を (無いときだけ) 乱数で作り、これを適用。`keycloak-cr.yaml` の DB の接続先を `keycloak-pgsql` に変更。Crunchy の `keycloak-db.yaml` は、旧案として残す | A/B/C/DH の実際の Deployment・Service・PVC と、イメージ・環境変数・資源・プローブ・ボリュームが一致 |
| 2 | `datamesh-console.sh` が、`SKUPPER_NAMESPACE`・`SKUPPER_SITE`・`SKUPPER_UI_URL`・`TRINO_TOKEN_URL`・`TRINO_CLIENT_ID` を検出して設定。`TRINO_CLIENT_SECRET` は、Secret `datamesh-console-trino-auth` から読む。`secrets.sh` は、この Secret を作ったら、Console を再起動する | 検出した値が、実際の値と完全に一致 |
| 3 | `datamesh-console.sh` が、Role・RoleBinding `datamesh-console-skupper-read` を作る | 実際の Role の内容 (`skupper.io/sites: get`) と同じ |
| 5 | `openshift/plugin-server.yaml` に、NetworkPolicy `allow-backstage-to-plugin-proxy` を追加 | 実際の spec と同じ内容 |

未対応: #4 (NetworkPolicy `ai-agent-k8s-api-egress`)、#6 (`chat-ui-build-pipeline` の削除)、#7・#8 (作り方の確認)、中身の比較。新しいクラスターでの通しの検証 (棚卸しの (e)) は、未実施。
