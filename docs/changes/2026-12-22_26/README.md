# 工場デモの実装と、運用の道具の整備 (2026-12-22 〜 2026-12-26)

出典: 各リポジトリの `main` (ansible は `master`) のコミット履歴 (2026-12-22 以降) と、クラスターで確認した状態。

> 秘密情報 (パスワード・トークン・API キー) は、この文書に含めない。

## 1. 結果

- 受注 (A) → 生産管理 (B) → ファサード (B) → 工場 (当面は B の模擬工場) の流れを実装し、クラスタに配備した。通し確認は、一部が未実施。
- お客様向けの画面に、パーツを選ぶ見積りと注文、発送の目安、工程の表示、QR コード注文を追加した。
- Apicurio Registry を 3.x にした。
- 構築と運用を、ブラウザーから実行する画面 (Runner) を追加した。
- 画面の操作は [操作マニュアル](../../manual/README.md)、リリースは [アプリのリリース方法](../../release.md)、残件は [工場デモの構成と状況](../../factory-demo.md) を参照。

## 2. 利用者が使う画面の変更

| 画面 | 変更 |
|---|---|
| ショップ (web) | 「機材 → カラー → オプション → 見積り」の4段階の見積り。機体と部品の絵。見積りの5分間の取り置き |
| 発送の目安 | 「納期」を「発送」にし、今からの時間で表示 (1分未満は秒)。在庫が足りないときは補充の時間を足す。取り付けのない構成は「すぐ発送」 |
| 注文状況 | 工程 (「加工」は「組立」に)、発送、配送を表示。「担当」列は「購入番号」に。接続すると直近の状態を表示 |
| 購入履歴 | 仮名で引く。注文者名をブラウザに覚える |
| 観客向け (web) | QR コード注文のページと会場画面。入口を制限 |
| 生産管理 (production-control) | 担当者画面、機材と部品の対応表と在庫 (部品表を統合)、ヘッダーをバックオフィスの配色に |
| バックオフィス (homeoffice-ui) | 上部メニューの構成に作り替え。パーツ在庫の管理と補充、品目のイラスト、24時間の注文数のグラフ、日本語のタイトル |

## 3. アプリの変更

| アプリ | 変更 |
|---|---|
| web | 見積り、工程の表示、QR コード注文、仮名での照会 |
| counter | 工場連携 (注文の状態と時系列、製造の指示) |
| production-control (新規) | 在庫の引き当て、受付順の計画、特急、取り付けと取り寄せの時間を入れた発送の重み付け、部品表、在庫切れは補充待ち |
| factory (新規) | 模擬工場。設備の形式の指示を受け、結果を公開する |
| qdca10 / qdca10pro | 工場の手前のファサードを追加。指示の形式を設備の形式に変換する |
| inventory | パーツの在庫 (初期値 999)、消費の指示の受信、在庫の公開、補充の目安時間 |
| homeoffice (backend) | パーツ在庫の一覧と補充の API、`liveOrders` の期間指定 |

## 4. 構成と、動きが変わる点

| 変更 | 内容 |
|---|---|
| production-control の配置 | B サイトに置く |
| トピックの接頭辞 | `cmd-` を `request-` / `response-` に |
| クラスタをまたぐメッセージ | 発行元のスキーマレジストリを読む |
| Apicurio Registry | 3.x。2.x からの移行スクリプトを追加。呼び出し先は `ccompat/v7` |
| 工場クラスタ F | 定義を追加。できるまで、模擬工場は B |
| Argo CD | Application に `ServerSideDiff=false`。管理者を初期設定に入れる |
| アプリの CI/CD | 品質ゲートと候補環境の検査を通ったら自動で Sync。production-control と factory にも定義を追加 |

## 5. データプロダクトと Console

### datamesh-dataproducts

- `dataproduct/dataproduct-<名前>/` に置き場所をまとめ、Application の名前を `datamesh-<名前>`、Pipeline の名前を `release-datamesh-dataproducts` にした。
- Topic オンボーディング (依頼の検査、承認からの Sync) を追加した。
- 工場デモの 8 つのプロダクトの定義を追加した。
- お客様名と会員番号を仮名にした。切り替えの手順書を追加した。
- 公開前の検査で、項目の削除と改名を差し止める。
- スキーマの指定、初回リリースの読み始め位置 (重複の防止)、完了イベントの金額を直した。
- サーバレス基盤 (Knative) の導入定義を追加した。

### datamesh-console

- 接続台帳と、宣言とのずれの一覧、接続の検査 (規則 C、D) を追加した。
- OpenMetadata のパイプラインと Job の停止を検知して、提案にする。
- 承認の状況の表示と、左メニューを見直した。
- 工場デモの 8 つのデータプロダクトを追加した。

## 6. 構築と運用 (quarkusdroneshop-ansible)

| 分類 | 変更 |
|---|---|
| Runner (新規) | `droneshop.sh` をブラウザーから実行する画面。Podman のコンテナで動く。設定、履歴、比較、テンプレート |
| `droneshop.sh` | `verify`、`preflight`、`overview`、`history`、二重実行の防止、認証情報のキーチェーン保管とログの伏せ字 |
| Operator | 導入を Ansible に移した |
| 再構築 | データの保存と復元のスクリプト |
| GPU | 米国で取れないとき APAC の EC2 で Qwen4 を動かす。Qwen3 は廃止 |
| Developer Hub | 新規構築は 2.1 |
| 削除 | Rundeck、Semaphore、Tower、Helm デプロイ、Cypress、MongoDB の定義 |
| 不具合の修正 | PostgresCluster の `openshift: true`、inventory-outbox の読み直し、ConfigMap 参照の環境変数を上書きしない、ほか |

## 7. その他

| リポジトリ | 変更 |
|---|---|
| developerhub-skeleton | Topic のデータプロダクト化を依頼するテンプレートを追加。`template.yaml` を改名 |
| datamesh-ai-agent-platform | Watcher の軽い巡回 (sense) と重い巡回 (enrich)、Trino のトークン更新、APAC の GPU 確保 |
| tekton-pipelines | JDK 25 の Maven Task を追加、古い Task を削除 |
| quarkus-droneshop-demo-edge | 要件定義書、設計書、デモの進行台本 |
| quarkusdroneshop-documentation | 操作マニュアル、工場デモの状況、リリース方法 |

## 8. 反映していないもの (2026-12-26 時点)

- production-control の 2 コミット (部品表の統合、README) と、demo-edge の 1 コミットは、未 push。
- 残件は [工場デモの構成と状況](../../factory-demo.md#残件) を参照。
