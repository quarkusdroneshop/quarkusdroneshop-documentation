# プロビジョニング方法

droneshop のデモ環境は、[quarkusdroneshop-ansible](https://github.com/quarkusdroneshop/quarkusdroneshop-ansible) で構築します。ここでは概要だけを示します。詳しい手順は、そのリポジトリの文書を参照してください。

## 概要

入口は `droneshop.sh` です。Operator の導入、ミドルウェア、サイト間の接続、アプリの CI/CD、データプロダクトを、決まった順に構築します。

| 層 | 使うもの |
|---|---|
| Operator とミドルウェア | Ansible |
| サイト間の接続 | Skupper、KafkaMirrorMaker2 |
| アプリの配備 | Tekton、Argo CD |
| 実行画面 | Runner (ブラウザーから `droneshop.sh` を実行する) |

構築先は、A (受注)、B (生産管理と製造)、C (本部)、DH (Developer Hub、OpenMetadata、AI Agent) です。標準 (multi) ではサイトごとに別の OpenShift クラスターを使い、F (工場) は任意です。[1 つのクラスターにまとめる構成 (single)](#1-クラスタにすべて構築する-single) もあります。

## 流れ

はじめに、作業用のフォルダを作り、`quarkusdroneshop-ansible` を clone します。以降のコマンドは、その中で実行します。

```bash
mkdir -p quarkusdroneshop && cd quarkusdroneshop
git clone https://github.com/quarkusdroneshop/quarkusdroneshop-ansible.git
cd quarkusdroneshop-ansible
```

次に登録します。デプロイで使うほかのリポジトリは、`init` の最後に、隣のフォルダに無いものを確認してから clone します。あとから実行するときは `./droneshop.sh repos` です。

```bash
./droneshop.sh init
```

```bash
./droneshop.sh up --dry-run
```

```bash
./droneshop.sh up
```

```bash
./droneshop.sh verify
```

`up` は、DH で `openmetadata` (DB の復元を含む) の後に `openmetadata-register` (git のデータプロダクトと用語の登録) を実行します。

`up` だけでは終わりません。Argo CD の Sync と、工場連携の有効化などを手で行います ([構築ガイド](https://github.com/quarkusdroneshop/quarkusdroneshop-ansible/blob/master/docs/build-guide.md) の 3.4)。

## バックアップと復元

クラスターを作り直す前に、次を実行します。保存先は `backup-dh-export/<日時>/` で、Secret を含みます。

```bash
./script/backup-for-rebuild.sh
```

構築と復元は、全部の段階が成功した最新の分を使います。

## 1 クラスタにすべて構築する (single)

A・B・C と DH を、1 つの OpenShift クラスターに作ります。

> 一部の動作は実際のクラスターで確認していますが、作りたてのクラスターでの通しの完走は、まだ確認していません (2026-12-30 時点)。

| 項目 | single での動き |
|---|---|
| クラスター | OpenShift 4.21 が 1 つ (4.22 では Kafka が Ready にならない) |
| Namespace | アプリは `quarkusdroneshop-demo-a`、`-b`、`-c` |
| サイト間の接続 | Skupper を使わず、クラスター内の Service でつなぐ |
| 工場クラスター F | 使えない (模擬工場は B の Namespace で動く) |

Runner では、テンプレート「1 クラスタにすべて構築」を選び、接続先の API URL を 1 つ設定します。端末では、`clusters.env` に `TOPOLOGY=single` と `SITE_A_API` を書いて、次を実行します。

```bash
./droneshop.sh login --site A
```

```bash
./droneshop.sh up --site A,B,C,DH
```

手順の全体と、使う Namespace の一覧は [Runner の使い方](https://github.com/quarkusdroneshop/quarkusdroneshop-ansible/blob/master/docs/runner.md) の 3.2 を参照してください。

## 構築のあとに手動で行うもの

画面からのデータの初期化を使う場合は、合言葉を入力して次を実行します。

```bash
./script/data-reset-setup.sh --apply
```

## 詳しい文書

| 文書 | 内容 |
|---|---|
| [構築ガイド](https://github.com/quarkusdroneshop/quarkusdroneshop-ansible/blob/master/docs/build-guide.md) | プロビジョニングの方法、事前準備、構築の手順、ステージ一覧 |
| [Runner の使い方](https://github.com/quarkusdroneshop/quarkusdroneshop-ansible/blob/master/docs/runner.md) | 起動と画面の操作 |
| [運用手順書](https://github.com/quarkusdroneshop/quarkusdroneshop-ansible/blob/master/docs/runbook.md) | コマンド、日常の運用、トラブルシュート |

アプリを直して反映する手順は、[アプリのリリース方法](release.md) を参照してください。
