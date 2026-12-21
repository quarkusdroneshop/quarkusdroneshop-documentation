# Coding Agent ウィザードの安定化と、Pipeline・入力欄の整備 (2026-12-19 〜 2026-12-21)

Developer Hub (RHDH) のウィザードから、Coding Agent (Orchestrator、Qwen4) に、最初の機能 (reward) を実装させる流れを、最後まで通すための作業の記録。
出典: 各リポジトリのコミット履歴 (2026-12-19 以降)、クラスターで確認した状態。時刻は、クラスターの表示が UTC、日本時間は UTC+9。

> 秘密情報 (パスワード・トークン・API キー) は、この文書に含めない。

## 1. 結果

- ウィザードが、**固定手順のパイプライン**で、reward を最後まで実装した。PR #1 (`quarkusdroneshop/quarkusdroneshop-reward`) が自動でマージされ、B クラスターに reward がデプロイされた。
- A クラスターの Web が、会員の注文 (合計 100 ドル以上) に、リワードポイントを表示した (50 → 330 ポイント。reward の `/q/health/ready` が通ると、Web が表示する)。
- 実装の所要時間は、約 1 分 (試行 1 回)。

## 2. 経緯と原因

Coding Agent が、PR を作れない失敗を繰り返した。原因と対応は次のとおり。

| 症状 | 原因 | 対応 |
|---|---|---|
| `ClassNotFoundException` (独自のシリアライザ) | DLQ と独自の Avro デシリアライザの組み合わせ | 配線の検査ルール `input-dlq-serializer-unset`、`input-avro-custom-deserializer` と、プロンプトの規則 |
| 「ツール呼び出しの上限」(48) | 呼び出し回数の不足 | 上限を 96 に (`CODING_MAX_TOOL_ITERATIONS`) |
| 調べるだけの呼び出しが 255 回続く、独自パッケージ `com.example.*` を作る | 書き始めない | 「調べるだけ」の連続の上限 (`CODING_MAX_READONLY_STREAK`、既定 14) と、プロンプトの規則 |
| コンパイルエラー (存在しない `Strategy.PROCESSING`) を直せない | Maven のエラーを読めない | `run_maven` が、エラーの一覧 (`errors`) を返す |
| 「続き」でリポジトリを聞き返す | Orchestrator の Pod 入れ替えで、会話の記憶が消えた | 「続き」の依頼に、リポジトリ・仕様・追加の指示を入れる。**ウィザード実行中は、再ビルドしない** |
| 出力の項目名が違う、金額の小数が落ちる、完了の判定がない | 仕様の読み違い | 送信トピックの契約、入力の説明、`AvroFields` (スキーマの scale で decimal を読む) |

方針は、**Qwen4 のまま、コードで手順を固定する** (ウィザードの動作を優先)。

## 3. 実装パイプライン (datamesh-ai-agent-platform)

ウィザードの依頼 (「Developer Hub のウィザードからの実装依頼」) を検出すると、LangGraph のノードが、Agent の自由な呼び出しではなく、次の手順を実行する。

1. リポジトリ取得 → 2. ブランチ `feature/<仕様名>` → 3. 仕様の読み込み (未完成なら質問を返して終了) → 4. 材料集め (送信トピックの契約、受信スキーマ、既存コード) → 5. Qwen4 が、全ファイルを出力 (最大 4 回。検査の失敗は、次の試行に渡す) → 6. `mvn test` → 7. 検査 (契約の項目名、仕様の網羅、入力設定) → 8. コミット、push、PR 作成、初期段階はマージ。

| ファイル | 内容 |
|---|---|
| `tools/coding/implement_pipeline.py` | 手順の本体と検査 (`validate_files`、`check_contract`) |
| `agent/orchestrator/coding_pipeline.py` | 実際のツールとの接続。`CODING_PIPELINE=0` で無効にできる |
| `prompts/coding/pipeline.md` | パイプライン用のシステムプロンプト |
| `prompts/coding/topic_contracts.yaml` | 送信トピックの契約 (例: `rewards` は `customerName`、`orderId`、`rewardAmount`) |
| `prompts/coding/input_docs/` | 受信トピックの意味の説明 (例: 完了の判定) |

- 検査: `src/{main,test}/java/io/quarkusdroneshop/**.java` 以外は書かない。`@Incoming` は `KafkaService.java` だけ。`Strategy.PROCESSING` と `@QuarkusTest` は不可。
- **進捗の表示**: `[n/8]` と経過時間を、各ステップに付ける。生成中と `mvn test` の間は、20 秒ごとに経過を出す。`mvn` の件数と、問題の内容 (最大 5 件) も出す。タスクのログに、そのまま出る。
- 制約: 実装済みの受け取った注文の記録は、メモリ上のため、再起動すると、再度付与する。

## 4. ウィザードとスケルトン (developerhub-skeleton)

### 4.1 テンプレート (`template.yaml`)

- **Pipeline を、qdca10 と同じ方式にそろえた**: 本番の Deployment は消さず、隔離した `<app>-candidate` を起動し、DAST (wapiti) の対象にする。終わったら、candidate を削除する。品質ゲート (`release-gate.json`) を通ったときだけ、ArgoCD が自動で Sync する。通らないときは OutOfSync のまま止め、人が ArgoCD で Sync する。
- ArgoCD の Role・RoleBinding・Application を作るステップを足した。**Application が無いと、`argocd-release` はリリースをスキップする** (アプリは、デプロイされない)。
- クラスターの選択:
  - 「アプリケーション情報」の項目を「クラスターのタイプ」から「クラスター」にし、`A クラスター (5v9sq.sandbox3948)` の形で表示する。既定は A。
  - 「Tekton 情報」に、「Tekton のクラスター」の選択がある (Pipeline の作成先とテストレポートの URL)。既定は A。
- Avro の入力 (`dataproduct-*`) のとき、レジストリの URL を、Pipeline の `deploy/base` の環境変数で渡す。受信トピックは、複数選べる (JSON と Avro の混在)。

### 4.2 スケルトン (`skeleton/`)

- 新規: `deploy/base/`、`deploy/candidate/`、`argocd/` (Application、RBAC、README)、`AvroFields`、`ArchitectureTest`、`.gitignore`。
- `deploy/candidate` は、受信チャンネルをすべて無効にし (`-Dmp.messaging.incoming.<ch>.enabled=false`)、送信先を `<トピック>-candidate` にする。本番の下流を汚さない。
- 共通 Task: `argocd-release` を足し、`git-clone`、`wapiti-scan` を `tekton-pipelines` の最新にそろえた。レポートに `release-gate.json` を出す。
- `application.properties`: DAST の指摘に対応するセキュリティヘッダ、Health UI の無効化。120 文字を超える行の折り返し (Checkstyle)。
- Checkstyle と maven-arch の失敗を直した: `ArchitectureTest` が無く、テストが 0 件で失敗していた。未使用の `Qdca10Result`、`Qdca10proResult` を削除し、`if` の波括弧と末尾の改行を直した。描画したプロジェクトで、Checkstyle 違反 0 件、`ArchitectureTest` 5 件の成功を確認した。

### 4.3 入力欄 (`plugins/coding-spec-field`)

- 枠と文字の余白を、約半分にした。入力文字は 12px。
- 「入力の確認」の警告を、**チェック項目**にした (満たすと `☑` と緑。未達は `☐` と通常の文字色。オレンジの背景は、やめた)。
- トピックの選択リストは、説明を最初の 1 文だけにし、56 文字で切る (長い説明で、リストが画面の外まで広がっていた)。

## 5. クラスターの変更

| 対象 | 変更 |
|---|---|
| DH | Orchestrator を、複数回、再ビルドして配備。`CODING_MAX_TOOL_ITERATIONS=96` |
| DH | RHDH プラグインを、`update-plugin-21` で、3 回配備 (入力欄、チェック項目、選択リスト) |
| B | ArgoCD の権限 (`ArgoCD` リソースの `spec.rbac`) に、`g, admin, role:admin` を足し、`scopes` を `[groups, email]` にした |

## 6. 運用上の注意

- **Orchestrator を再ビルドするのは、ウィザードの実行中を避ける。** Pod が入れ替わると、会話の記憶が消え、「続き」が失敗する。
- **Orchestrator のロールアウトが詰まることがある。** 監査ログ用のディスク (`ai-agent-audit`、RWO) を、古い Pod と新しい Pod が、別のノードで取り合う。起動待ちで止まったら、`replicas` を 0 にして、戻す (1〜2 分止まる)。更新方式を `Recreate` にすると、防げる (未実施)。
- **ArgoCD に Application が出ないとき**: 権限の照合に使う項目 (`scopes`) と、`policy.csv` を確認する。OpenShift (Keycloak) でログインするユーザーは、グループを持たず、`email` の値 (例: `admin`) で来る。
- **GPU**: Qwen4 (`vllm-qwen4-35b-a3b-2a`、g6e.12xlarge) を使う。自動停止は、延長しない限り、設定時刻に停止する (コストは、約 10.5 ドル/時)。Qwen3 と 1 GPU の MachineSet は、廃止済み。
- Node 24 が、プラグインのビルドに要る (Node 18 では、ビルドもテストも動かない)。

## 7. 残っていること

- reward リポジトリの Checkstyle 違反 (`RewardService.java` の未使用 import、`KafkaService.java` の長い行)。
- 付与済みの注文の記録を、永続化する。
- Orchestrator の更新方式を `Recreate` にする。
- A・C クラスターの ArgoCD の権限 (B と同じ設定が要るかもしれない)。
- 新しいウィザードの Pipeline の、クラスターでの通し確認 (Role・Application の作成、candidate、ArgoCD の Sync)。RHDH のプロキシの権限で、`openshift-gitops` に作れるかは、未確認。
- 古い資源: B の `reward-test-report` (quarkusdroneshop-cicd、7 日以上前)、トピック `rewards-out`。

## 8. コミット

### datamesh-ai-agent-platform
`ecc3cc0`、`a6a6458`、`5c45423`、`1523eb9`、`b40712a`、`b52b9ee`、`5623298`、`2c5d585`、`dcbbbd5`、`0739f25`、`77d7510`、`ac0133c`、`b854270`、`6383cd1`、`044b12d`、`f15f311`

### developerhub-skeleton
`b548361`、`58d53a5`、`73b79dc`、`4d07b10`、`c36a0ee`、`8656648`、`ae6a106`、`4a05873`、`cbc499a`、`f8a2e8a`、`d2a4fc0`、`3585434`、`356e182`、`f291c34`、`babeb20`、`3b38a25`、`af00ca3`、`ead830a`、`d436ba7`、`8cbfbb8`

### quarkusdroneshop-ansible
`d5bfaa7`、`0d3660f`、`2ffab4f`、`48ee7fe`、`4d43481`、`0d53c47`、`a7e830a`、`1059c23`、`8e18899`
