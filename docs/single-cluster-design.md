# 1 クラスタ構成の設計 (A・B・C を 1 つの OpenShift に集約する)

作成: 2026-12-28。状態: **実装済み (2026-12-29〜30)。実機の確認は一部**。作りたてのクラスタでの通しの完走は未確認 (2026-12-30 時点)。作り方は[プロビジョニング方法](provisioning.md)を参照。

以下は設計した時点の内容で、「今」「案」はその時点を指す。数値は 2026-12-28 のコードと稼働中の A・B・C・DH から読んだもの。実装では、CI (`quarkusdroneshop-cicd`) と Keycloak (`keycloak`) の Namespace は 1 つにした。

## 1. 目的と前提

- A・B・C (と DH) を、3 ノードの OpenShift クラスタ 1 つで動かす。
- サイトは Namespace で分ける: `quarkusdroneshop-demo-a` / `-b` / `-c`。
- 今の複数クラスタ構成も、引き続き使えるようにする (指定がなければ `quarkusdroneshop-demo` のまま)。
- 工場クラスタ F は対象外。F が無い間の模擬工場は、今までどおり B (`-b`) で動かす。

**未確定の前提**: ノードの種類 (m6a.8xlarge を想定)、3 台がコントロールプレーンを兼ねるか、AZ の分け方。

## 2. 構成

| 対象 | 今 | 1 クラスタ構成 |
|---|---|---|
| アプリ、Kafka、PostgreSQL、Apicurio、Flink、MinIO、Lakekeeper、Trino | 各クラスタの `quarkusdroneshop-demo` | `quarkusdroneshop-demo-{a,b,c}` に 1 組ずつ |
| MirrorMaker2 | クラスタ間 | Namespace 間 (残す) |
| Skupper | クラスタ間の接続 | 使わない (クラスタ内の Service 名で接続) |
| Operator、monitoring、ディスク | クラスタごと | 1 回だけ |
| CI (`quarkusdroneshop-cicd`) | クラスタごと | 1 つにまとめる (案) |
| Keycloak (`keycloak`) | A・B・C・DH に 1 つずつ | 1 つにまとめる (案) |
| DH の機能 (RHDH、OpenMetadata、Console、AI Agent など) | DH クラスタ | 同じクラスタの今の Namespace |

Kafka (`shop-cluster`)、DB (`droneshopdb`)、ConfigMap (`droneshop-config`) などの資源名は変えない。Namespace が違うので衝突しない。

Namespace を 1 つにまとめない理由:

- counter と homeoffice が、どちらも `droneshop` スキーマに `orders` と `lineitems` を持つ。
- homeoffice や Flink は、ミラー先のトピック名 (`shop-asite.…`、`shop-bsite.…`) を読む。
- 3 サイトの Kafka・DB・ConfigMap が同じ名前。

## 3. 設定の持ち方

`clusters.env` に次を足す (案)。

```sh
TOPOLOGY=single        # 指定なしは multi (今の動き)
```

- `droneshop.sh` に `site_ns <サイト>` を作る。`single` なら `quarkusdroneshop-demo-<a|b|c>`、それ以外は `quarkusdroneshop-demo`。
- 子のスクリプトには `DEMO_NS` (または `NAMESPACE`) で渡す。各スクリプトは `${NAMESPACE:-quarkusdroneshop-demo}` の形にそろえる。
- Git で配るマニフェスト (ArgoCD、kustomize) は、実行時の変数が使えないので、`deploy/overlays/single` を足す。

## 4. 変更箇所

`quarkusdroneshop-demo` を直接書いている行は約 450 行 (`*.md` と `docs/` を除く。テストを含む)。

### 4.1 構築スクリプト (`quarkusdroneshop-ansible`: 179 行 / 82 ファイル)

| 対象 | 内容 |
|---|---|
| `droneshop.sh` | `DEMO_NS` の固定をやめて `site_ns` にする。`sync_site_config`、`load_pseudonym_secret`、`apicurio_url_of`、`kafka_external_of` の参照先 |
| `script/ocpdeploy.sh` | `NAMESPACE` の固定 (40 行目)、サイト自動判定 (`detect_dataproducts_site` はドメインで判定するため、`single` では `--site` を必須にする)、Skupper の手順 |
| `ocp_cleanup` | **要注意。** `openshift-operators` の Operator をすべて消すので、`single` では 1 サイトの削除で全サイトが壊れる。Namespace の中だけを消すように変える |
| `script/` のほかのスクリプト | `NS=` / `NAMESPACE=` の固定 (`dataproducts-seed.sh`、`dataproducts-sync.sh`、`kafka-delete-topic.sh`、`podman.sh`、`postgres.sh` など) |
| `files/deploy-quarkusdroneshop-ansible.sh`、`defaults/main.yml`、`playbooks/factory-platform.yml`、`templates/` | `project_namespace` |
| `openshift/` | `droneshop-configmap.yaml`、`postgres-cluster.yaml`、`dataproducts/*`、`factory-demo/*` の `namespace:` と Service の FQDN |
| `openshift/catalog-info.yaml` | RHDH カタログの接続先と Namespace (サイト間の名前が 68 行) |
| 実行計画 | `skupper-issue`、`skupper-link`、`skupper-dh` を `single` では飛ばす。`disk`、`monitoring`、`operators` は 1 回にする |
| 並行実行 | `single` では `PARALLEL` を無効にする (サイトごとの並行化は、別々のクラスタが前提) |
| `tests/` | `single` の場合の試験を足す |

### 4.2 アプリ (counter、web、inventory、qdca10、qdca10pro、homeoffice、homeoffice-ui、homecustomer-ui、production-control、factory、reward)

| ファイル | 内容 |
|---|---|
| `deploy/base/deployment.yaml` | 内部レジストリのイメージのパスに Namespace がある |
| `argocd/application.yaml` | 配備先の Namespace |
| `pipeline/*/pipeline/deploy-pipeline.yaml` | 配備先の Namespace (1 ファイルに 4〜8 行) |
| `pipeline/*/resources/droneshop-configmap.yaml` | `namespace:` |
| homeoffice | `application.properties` (4 行)、`DataResetResource.java`、`PodStatusResource.java` |
| homeoffice-ui | 画面の既定のホスト名 (`SystemComponents.tsx`、`ClusterSettings.tsx`、`GeneralSettings.tsx`) |
| `tekton-pipelines` | 共通 Task と RoleBinding (5 ファイル) |

### 4.3 データと運用

| リポジトリ | 内容 |
|---|---|
| `datamesh-dataproducts` (66 行 / 49 ファイル) | `sites/*/kustomization.yaml`、トピックの定義、`release/gen_deploy.py` |
| `datamesh-console` | `gen_deploy.py`、`app.py`、デモ用の RBAC。サイトごとの kubeconfig を前提にした部分 |
| `datamesh-ai-agent-platform` (44 行) | 参照先の Namespace、NetworkPolicy、サイトごとのトークン発行 |
| `datamesh-gangiperformancesuite` | 監視対象の Namespace |
| OpenMetadata | 3 サイトを別サービスとして登録している接続先 (ホスト名) |

## 5. サイト間の接続

今は Skupper の Service (`external-shop-cluster-*`) を使っている。`single` では次に置き換える。

| 用途 | 今 | `single` |
|---|---|---|
| MirrorMaker2 の接続元 | `external-shop-cluster-kafka-bsite:9094` | `shop-cluster-kafka-bootstrap.quarkusdroneshop-demo-b.svc:9092` |
| Apicurio | ほかのクラスタの Route | 同じ (Route のままで動く)。Service 名への変更は後でよい |
| PostgreSQL | `external-shop-cluster-postgres-asite` | `droneshopdb-ha.quarkusdroneshop-demo-a.svc` |

- 内部リスナー 9092 は、TLS も認証もない設定なので、Namespace をまたいで接続できる見込み。
- NetworkPolicy が Namespace 間を止めないかは、実機で確認する。
- 外部リスナー (LoadBalancer) は要らなくなり、ELB を減らせる。

## 6. 容量

| 項目 | 必要量の見込み | 3 台 (m6a.8xlarge) | 備考 |
|---|---|---|---|
| CPU 要求 | 約 50 コア | 約 94 コア | 1 台停止でも足りる |
| メモリー要求 | 約 100 GiB | 約 366 GiB | 同上 |
| Pod 数 | 約 350 | 750 | |
| EBS ボリューム | 66 個 (約 725 GiB) | 78 個 (1 台 26 個) | **1 台停止すると 52 個で、足りない** |

- クラスタ共通部分の重複が減る量は推定。
- m6a.4xlarge を 3 台では、CPU が足りない。
- ボリュームの対策は、4 台にする、一部の Kafka やストレージの台数を減らす、のいずれか。
- EBS は AZ をまたげないので、3 台を別の AZ にすると、止まったノードの Pod はほかの AZ に移れない。

## 7. 進め方

| 段階 | 内容 | 完了の確認 |
|---|---|---|
| 1 | Namespace 名を設定で変えられるようにする (`multi` の動きは変えない) | 既存の試験がすべて通る。`multi` の dry-run の差分がない |
| 2 | `single` の実行計画、削除の範囲、接続先の置き換え | 偽の `oc` の試験 |
| 3 | 新しいクラスタに A (`-a`) だけを配備 | 注文の作成と処理 |
| 4 | B と C を足し、MirrorMaker2 をつなぐ | C の画面に A と B のデータが出る |
| 5 | アプリの overlay と Pipeline | Pipeline から各 Namespace に配備できる |
| 6 | DH の機能と Console、OpenMetadata | 系譜とカタログが 3 サイトを表示する |

段階 3 以降は、新しいクラスタが必要。今のクラスタは変更しない。

## 8. 決めること

1. CI の Namespace と Keycloak を 1 つにまとめるか。
2. ノードの種類と台数 (ボリュームの上限に直結する)。
3. 複数クラスタ構成を残すか (残さないなら、設定の分岐を省ける)。

## 9. まだ調べていないこと

- Console の系譜と接続台帳が「サイト = クラスタ」に依存している範囲。
- Keycloak をまとめた場合の、レルムとクライアントの重なり。
- Trino と Lakekeeper の権限設定のサイトごとの差。
- `single` で 3 組の Kafka を同時に立てたときの起動時間。
