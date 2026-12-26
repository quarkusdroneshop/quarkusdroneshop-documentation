# アプリのリリース方法

droneshop の各アプリを、クラスタに反映する手順です。2026-12-26 時点の定義をもとにしています。

## 流れ

```
git push (GitHub の main)
  → Tekton パイプライン (検査、テスト、ビルド、候補環境での検査)
  → 品質ゲート
       通った   → Argo CD が自動で Sync (リリース完了)
       通らない → 承認待ち。人がレポートを見て Argo CD で Sync
```

パイプラインは GitHub の `main` を取得します。**push していない変更は、リリースされません。**

## アプリとパイプライン

パイプラインは、各クラスタの `quarkusdroneshop-cicd` にあります。リポジトリ、パイプライン、Argo CD の Application の対応は次のとおりです。

| リポジトリ | サイト | パイプライン (`build-and-push-` を省略) | Application (`openshift-gitops`) |
|---|---|---|---|
| quarkusdroneshop-web | A | `quarkusdroneshop-web` | `quarkusdroneshop-web` |
| quarkusdroneshop-counter | A | `quarkusdroneshop-counter` | `quarkusdroneshop-counter` |
| quarkusdroneshop-production-control | B | `quarkusdroneshop-production-control` | `quarkusdroneshop-production-control` |
| quarkusdroneshop-inventory | B | `quarkusdroneshop-inventory` | `quarkusdroneshop-inventory` |
| quarkusdroneshop-qdca10 | B | `quarkusdroneshop-qdca10` | `quarkusdroneshop-qdca10` |
| quarkusdroneshop-qdca10pro | B | `quarkusdroneshop-qdca10pro` | `quarkusdroneshop-qdca10pro` |
| quarkusdroneshop-factory | B (F ができるまで) | `quarkusdroneshop-factory` | `quarkusdroneshop-factory` |
| quarkusdroneshop-homeoffice | C | `quarkusdroneshop-homeofficebackend` | `quarkusdroneshop-homeoffice-backend` |
| quarkusdroneshop-homeoffice-ui | C | `quarkusdroneshop-homeoffice-ui` | `quarkusdroneshop-homeoffice-ui` |
| quarkusdroneshop-homecustomer-ui | C | `quarkusdroneshop-homecustomer-ui` | `quarkusdroneshop-homecustomer-ui` |

quarkusdroneshop-reward にもパイプラインの定義がありますが、A、B、C には配備していません。

## 手順

### 1. push する

```bash
env -u GITHUB_TOKEN git push
```

### 2. パイプラインを実行する

自動のトリガーはありません。手で実行します。

**画面から:** 対象のクラスタの OpenShift コンソールで、プロジェクト `quarkusdroneshop-cicd` の「Pipelines」を開き、前回の実行の「Rerun」を押します。

**コマンドから:** 対象のクラスタにログインして実行します。`--last` は、前回の実行と同じパラメーターと PVC を使います。

```bash
tkn pipeline start build-and-push-quarkusdroneshop-web -n quarkusdroneshop-cicd --last --showlog
```

同じアプリのパイプラインは、作業用の PVC が共通なので、1本ずつ実行します。

### 3. 結果を確認する

パイプラインの結果 `release-decision` を見ます。`report-url` でテストレポート、`argocd-url` で Application を開けます。

| `release-decision` | 意味 | 次にすること |
|---|---|---|
| `auto-synced` | 品質ゲートを通り、リリースした | 画面で確認する |
| `waiting-for-approval` | ゲートを通らなかった。Application にはイメージを設定済みで、OutOfSync のまま | レポートを確認し、リリースしてよければ Argo CD で「Sync」を押す |
| `skipped` | Application かイメージが見つからない | Application の有無とビルドのログを確認する |

品質ゲートは、ユニットテスト、E2E、アーキテクチャ (ArchUnit)、カバレッジ、Checkstyle、PMD、Semgrep、Gitleaks、Trivy、Wapiti (DAST) の結果で判定し、1つでも不合格なら承認待ちになります。項目はアプリによって異なります。

### 4. 画面で確認する

[操作マニュアル](manual/README.md) の画面を開いて確認します。

## 複数のアプリを変える場合の順番

1. 新しいトピックやスキーマがあれば、先にトピックを作り、スキーマを Apicurio に登録します (アプリは登録しません)。
2. データを**出す側**を先に、**読む側**を後にリリースします。

例: 部品表の機能は inventory → production-control → web の順です。

## ソースの変更以外

| 変えたもの | 反映のしかた |
|---|---|
| `deploy/` のマニフェストだけ | push して、Argo CD で「Sync」を押す (自動 Sync はありません)。イメージは前回のリリースのままです |
| `pipeline/` の定義 | `quarkusdroneshop-ansible` で `./droneshop.sh up --only cicd` を実行する (`--dry-run` で内容を確認できます)。全サイトのパイプラインと `droneshop-config` を適用し直します |
| `droneshop-config` の値 | ConfigMap を直し、対象の Deployment を再起動する |
| README などの文書だけ | リリース不要 |
| データプロダクト (datamesh-dataproducts) | 別のパイプライン `release-datamesh-dataproducts` と Argo CD の `datamesh-*` を使う。手順は datamesh-dataproducts の `docs/` |

## 戻すとき

Argo CD の Application の「History and Rollback」で、前の版に戻します。DB の表の変更 (Flyway) は戻りません。表を変えたリリースは、戻す前に影響を確認してください。
