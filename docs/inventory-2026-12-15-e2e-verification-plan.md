# 通し検証 (棚卸し (e)) の手順書と、事前に見つけた穴

作成日: 2026-12-15。コードを読んだだけで、実クラスターには何もしていない。

## 1. 前提

- 検証は、**新しいサンドボックス (A/B/C/DH の 4 つ、または DH だけ)** に対して行う。いまの稼働中のクラスターには、実行しない。
- 入口は `quarkusdroneshop-ansible/droneshop.sh up`。ステージは `PLAN_UP="login rhdh-setup keycloak platform skupper-issue skupper-link skupper-dh config cicd dataproducts rhdh-deploy openmetadata console aiagent secrets"`。
- 先に、`./droneshop.sh up --dry-run` で、実行順だけ確認できる。

## 2. 必要な入力 (人が用意するもの)

| 入力 | 置き場所 | 備考 |
|---|---|---|
| 各クラスターの API URL とトークン (またはユーザー/パスワード) | `clusters.env` | トークンは 24 時間で切れる。ご自身で入れる |
| GitHub トークン | `clusters.env` の `GITHUB_TOKEN` または `gh auth` | 無いと `rhdh-deploy` で入力を求められる |
| `CODING_GITHUB_TOKEN`、`CODING_ANTHROPIC_KEY` | `.droneshop/secrets.env` | `secrets.sh` の外部 Secret。未設定だと、`check` が「未設定」と報告する |
| LLM | `LLM_API_BASE_URL` / `LLM_API_KEY`、または GPU (`ENABLE_VLLM`) | GPU は課金される。検証では `ENABLE_VLLM=0` を推奨 |

## 3. コードを読んで見つけた穴 (検証前に直すか、承知のうえで進める)

| # | 内容 | 影響 | 案 |
|---|---|---|---|
| 1 | **Argo CD の Application (`datamesh-console`、`ai-agent-dev`) を作る手順が `up` に無い** (YAML は、`datamesh-console/deploy/argocd/`、`datamesh-ai-agent-platform/deployment/argocd/` にある) | 新しい DH では、GitOps が無い。Console は `datamesh-console.sh` が直接作るので、動きはする | `up` に、Argo の Application を適用するステージを足す (OpenShift GitOps の導入も含む) |
| 2 | **OpenShift AI の導入が RHOAI 2.x の書き方** (`aiagent.sh` の DataScienceCluster)。実際は 3.5.6 | 新しい DH で、3.5 にならない。棚卸しの (c) | (c) で、3.5 のステージにする |
| 3 | **`droneshopdb` (Crunchy) と DB ウォッチドッグ、Debezium 用の論理スロットは、Ansible 側** (`tasks/`、`templates/`)。`droneshop.sh up` は、Ansible を呼ばない | A/B/C で、`up` だけでは、DB まわりが揃わない可能性。`platform` ステージ (`ocpdeploy.sh setup`) が、どこまで作るかは、未確認 | 検証で確認する。足りなければ、`platform` から Ansible を呼ぶ、または手順書に順序を書く |
| 4 | **対話が残る箇所**: `aiagent.sh` の PostgreSQL パスワード、OpenMetadata の JWT、vLLM の URL (自動取得できないとき)、サイトの API/ユーザー/パスワード (`mm2_tokens` の旧経路) | 無人で通らない場合がある | 3 つの入力は、環境変数 (`POSTGRESQL_PASSWORD`、`OPENMETADATA_JWT_TOKEN`、`LLM_API_BASE_URL`) で、事前に渡せる。`clusters.env.example` に、書いてある |
| 5 | Keycloak の管理者は、`keycloak-initial-admin` Secret から自動取得 | 問題なし | - |
| 6 | DH のデータ (OpenMetadata、RHDH のカタログ、Keycloak のユーザー、Console の `/data`) は、`up` では復元されない | `up` 後は、空の状態 | 棚卸しの (d) |
| 7 | GPU の MachineSet (`gpu-machinesets.sh`) は、`aiagent` の vLLM 経路でのみ作られる | `ENABLE_VLLM=0` なら、作られない | 検証では、0 にする |

## 4. 検証の手順 (提案)

1. 新しいサンドボックスを用意し、`clusters.env` にご自身で入力する (トークンは、チャットに貼らない)。
2. `./droneshop.sh doctor` → `./droneshop.sh up --dry-run` で、順序と入力の不足を確認する。
3. DH だけで、`SITES="DH"`、`ENABLE_VLLM=0` で、`up` を通す (A/B/C を作らずに、DH 側の穴 (#1、#2、#4) を確認できる)。
4. 通ったら、A/B/C を足して、`skupper-*`、`config`、`cicd`、`dataproducts` を確認する (#3 は、ここで分かる)。
5. `./droneshop.sh secrets check` で、Secret が揃ったか確認する。
6. 見つかった穴を、このファイルの表に足し、コードに戻す。

## 5. 安全上の注意

- 新しいサンドボックスでも、`up` は、Operator の導入やルート作成など、多くを書き込む。実行は、ご自身の明示の許可のうえで行う。
- 稼働中の A/B/C/DH には、`up` を実行しない (`cluster-guard` が、記録済みの API と違うクラスターへの実行を止める)。

## 6. 対応状況 (2026-12-15)

- **#1**: `script/gitops.sh` と、`up` の最後のステージ `gitops` (DH) を追加。OpenShift GitOps Operator が無ければ導入し、`datamesh-console` と `ai-agent-dev` の Application を、無いときだけ登録する (既にあれば変更しない)。`up --dry-run` で、ステージの順序を確認済み。実クラスターでの実行は、未検証 (新しいサンドボックスで確認する)。
- **#4**: `in_site` は、元から `ASSUME_YES=1` を渡しているため、PostgreSQL のパスワード (自動生成)、OpenMetadata の JWT (自動取得)、vLLM の URL は、無人で通る。残っていた 2 か所を直した: `developer-hub.sh` の GitHub トークン (未設定なら、入力を待たずに、理由を出して止まる)、`aiagent.sh` の MM2 トークンの対話経路 (無人のときは、飛ばして、`secrets apply` の案内を出す)。
