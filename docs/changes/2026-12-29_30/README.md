# 変更の記録 (2026-12-29 〜 30)

出典は、各リポジトリのコミット履歴 (2026-12-28 の文書の更新より後。同日の変更を含む)。詳しい使い方は、各リポジトリの README にある。秘密の値は、この文書に含めない。

## 1 クラスタ構成 (single)

A・B・C と DH を、1 つの OpenShift クラスタに作れるようにした。指定がなければ、今までどおりサイトごとに別のクラスタ (multi)。作り方は[プロビジョニング方法](../../provisioning.md)を参照。

| リポジトリ | 内容 |
|---|---|
| quarkusdroneshop-ansible | `TOPOLOGY=single`、サイトごとの Namespace、Runner での切り替えとテンプレート、アプリ・Developer Hub・OpenMetadata・Console・gangi・AI Agent までの配備 |
| datamesh-console | サイトを Namespace の末尾で見分ける。Skupper を使わない構成では、OpsManager の Skupper の枠を出さない |
| datamesh-ai-agent-platform | single の overlay。サイトごとの Namespace と Kafka の接続先を指定できる |
| quarkusdroneshop-homeoffice | クラスタごとの Namespace を `K8S_NAMESPACE_A/B/C` で変えられる |
| quarkusdroneshop-homeoffice-ui | サービスの接続先にサイトの接尾辞を付ける |

## リポジトリごとのその他の変更

| リポジトリ | 内容 |
|---|---|
| datamesh-gangiperformancesuite | 負荷生成役 (複数の Pod で負荷を出す) と台数の設定、データの到着状況と到達時間の評価、画面の表示時間の測定、スパイクテスト、AI 評価の接続先に Claude を追加、テストレポートと品質の検査、バージョン 0.2.0 |
| quarkusdroneshop-ansible | RHOAI を 3.x にして前提の Operator (cert-manager、Service Mesh 3) を追加、Keycloak の標準ユーザーのパスワードの統一と追加の手順、OpenMetadata の登録後に検索の索引を作り直す、RHDH のビルドとマイグレーションの不具合の修正、並行実行の範囲の拡大 |
| quarkusdroneshop-homeoffice | 注文ボードに、失敗扱いと破棄した注文を出さない |
| quarkusdroneshop-homeoffice-ui、homecustomer-ui | システム画面が呼ぶ `/q/health/live` に応答する |
| quarkusdroneshop-factory | セキュリティ用のレスポンスヘッダーと HSTS |
| quarkusdroneshop-homeoffice、inventory、homecustomer-ui | パイプラインの修正 (candidate の削除、backend の待ち合わせ) |
| quarkus-droneshop-demo-edge | 設計資料をドキュメントのリポジトリへ移した |

## 未確認

- 1 クラスタ構成は、一部の動作を実際のクラスタで確認した。作りたてのクラスタでの通しの完走は、確認していない (2026-12-30 時点)。
