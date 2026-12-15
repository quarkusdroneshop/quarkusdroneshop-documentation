# developerhub-skeleton: 変更の記録 (2026-12-08 〜 2026-12-15)

Developer Hub (RHDH) の雛形 (スキャフォルダーのテンプレート、プラグイン、skeleton アプリ)。

出典: このリポジトリのコミット履歴 (2026-12-07 以降、マージコミットを除く)。時刻は、クラスターの表示が UTC、日本時間は UTC+9。

## 主な変更

- 12/08: skeleton を Quarkus 4.0.1 / UBI 10 / Java 25 に更新。クラスターのドメインを更新し、`kafka-topic-request` テンプレートを削除。
- 12/09: test-report と skupper-console のプラグインが、クラスターのドメインを app-config から読む。
- 12/10〜12/11: ワークスペースを **RHDH 2.1 (Backstage 1.54.9)** へ移行。test-report と data-catalog を、新フロントエンドシステムへ。menu-links プラグインを追加。skeleton から reward 固有の実装を除去。
- 12/11: ウィザードから、Coding Agent に最初の機能を実装させるスキャフォルダーのアクションを追加。12/13: Qwen4 前提に変更し、契約外入力と金額表現の欄、記入例と初期値を追加。

## 運用上の注意

- プラグインの integrity (dynamic-plugins) は、再ビルドのたびに更新する (ansible の `update-plugin-21`)。
- RHDH 2.1 の切り替えとロールバックの手順は、`quarkusdroneshop-ansible` の runbook にある。

## コミット一覧

| 日付 | コミット | 内容 |
|---|---|---|
| 12/08 | `d77eecc` | chore: upgrade skeleton to Quarkus 4.0.1 and UBI 10 / Java 25 images (#3) |
| 12/08 | `d4d09f2` | chore: update cluster domains, drop the kafka-topic-request template, tweak skeleton pipeline/pvc/test-report |
| 12/09 | `00ff925` | feat: read cluster domains from app-config in test-report and skupper-console plugins |
| 12/10 | `65fe75e` | feat(developerhub): move workspace to RHDH 2.1 (Backstage 1.54.9) |
| 12/11 | `857d914` | feat(plugins): migrate test-report and data-catalog to the new frontend system (RHDH 2.1) |
| 12/11 | `e641223` | refactor(skeleton): remove reward-specific implementation from the skeleton |
| 12/11 | `85292e8` | feat(developerhub): add menu-links plugin and update kafka-topic-request actions |
| 12/11 | `299884c` | feat(scaffolder): ウィザードから Coding Agent に最初の機能を実装させる |
| 12/13 | `bb20ea3` | feat(template): Coding Agent をクラスタ内の Qwen4 前提に変更し、契約外入力と金額表現の欄を追加 |
| 12/13 | `173b205` | feat(template): Coding Agent の入力欄に記入例と初期値を追加し、見出しを質問の形に変更 |
| 12/13 | `eeb5276` | feat(template): Coding Agent の仕様入力欄を独自の入力欄 (CodingSpecField) に変更 |
| 12/13 | `e90c437` | feat(action): ai:coding:implement の開始前に、Qwen4 が使えるまで待つ |
| 12/13 | `b1c5ef4` | feat(template): ウィザードの再構成と、Kafka トピック (受信・送信) の入力 |
| 12/13 | `a150850` | feat(template): 記入例の拡充と、機能要件の複数行化 |
| 12/13 | `aec5c29` | feat(plugin): 受信トピックの候補を、クラスタごとに出す |
| 12/13 | `f3319a8` | fix(plugin): 要件の行が undefined でも落ちないようにする |
| 12/13 | `520c3e3` | feat(template): Tekton のクラスターを、A / B / C から選べるようにする |
| 12/13 | `e3f2a24` | fix(plugin): 入力欄の余白を、テーマに負けないようにする |
| 12/14 | `bed7267` | feat(template): リポジトリ名を、quarkusdroneshop-<アプリケーション名> に固定する |
| 12/14 | `c8ee6aa` | feat(template): 送信トピックの作成依頼のステップを外す |
| 12/14 | `163d742` | feat(action): 通信の失敗に、通信先と原因を出す。Qwen4 の状態をログに出す |
| 12/14 | `e5f84d3` | fix(action): PR が作られなかったときは、成功にせず失敗にする |
| 12/14 | `bc443b4` | feat(action): 承認のあとに同じ応答が3回続いたら、中断する |
| 12/14 | `ce77444` | fix(action): 応答の受信が途切れたときは、承認を送って状態を取り戻す |
| 12/14 | `8160080` | feat(template): タイトルと説明を、AI Agent による Application の新規作成に変える |
| 12/14 | `9327bf5` | feat(plugin): 入力欄の文字サイズを 11px にする |
| 12/14 | `9bd2a07` | fix(action): 途中で見えた PR の URL を覚えておく |
| 12/14 | `c6fd197` | feat(template): リポジトリの main の保護で、PR のマージに承認を要求しない |
| 12/14 | `603858d` | feat(template): 完了画面に、AI Agent の応答と PR を出す |
| 12/14 | `644e091` | feat(template): 仕様の内容から README.md を作る |
| 12/14 | `3b2faa1` | feat(template): 仕様を TechDocs (docs/spec.md) に出す。techdocs-ref を付ける |
| 12/14 | `dad00af` | fix(pipeline): demo から cicd のイメージを取得できる RoleBinding を最初から付ける |
| 12/14 | `8efb1c6` | fix(coding): PR が無いまま応答が終わったとき、続きの実施を促す (最大 3 回) |
| 12/14 | `5c8ed23` | fix(template): 確認画面に「送信トピックが新規か」を出さない |
| 12/14 | `6e59d8f` | fix(coding): 促しのメッセージに、ルーターの目印を付ける (別のエージェントに回らないように) |
| 12/14 | `2e60362` | fix(template): Pod のテンプレートにも instance ラベルを付ける (トポロジーが Pod を見つけられるように) |
| 12/14 | `15a3409` | feat(template): quarkus-smallrye-health と probe、Route の TLS を足す (他のアプリが「動いているか」を確かめられるように) |

## 関連

- 全体のまとめ: [README.md](README.md)
