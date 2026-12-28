# 変更の記録 (2026-12-27 〜 28)

出典は、各リポジトリのコミット履歴。詳しい使い方は、各リポジトリの README にある。秘密の値は、この文書に含めない。

## リポジトリごとの変更

| リポジトリ | 内容 |
|---|---|
| quarkusdroneshop-homeoffice | 注文ボードの 5 段階 (完了の時刻を含む)、失敗した注文の分析・破棄・再投入、Pod の状態、合言葉付きのデータ初期化、在庫の補充を生産管理への依頼に変更 |
| quarkusdroneshop-homeoffice-ui | 上部メニューと見出しの統一、注文ボードの一覧化と完了後 30 秒で非表示、システム画面に工場 (F)、顧客360と生産管理へのリンク、初期化のボタン |
| quarkusdroneshop-homecustomer-ui | 画面の見た目の統一、マスク表示の切替、VIP マーク (注文 5 件以上)、ヘッダーの警告の整理 |
| quarkusdroneshop-web | 購入履歴を、名前を入力して表示 |
| quarkusdroneshop-counter | 本社からの注文の再投入の依頼を受け付ける |
| quarkusdroneshop-inventory | 再起動しても在庫を残す、機材の初期在庫を 9999、パーツ在庫の公開の再試行 |
| quarkusdroneshop-production-control | 補充の依頼の承認と在庫の画面、部品の詳細のポップアップ、HSTS と Route の Cookie の修正 |
| quarkusdroneshop-factory | Developer Hub の System と Tags を設定 |
| datamesh-console | データメッシュの地図の配置と保存、データプロダクトとアプリの接続の追加、利用申請の画面 |
| datamesh-dataproducts | 原則の巡回の CronJob、自動リリースのタイムアウトの修正、状態の列の型の修正、契約の案の追加 |
| datamesh-ai-agent-platform | GPU の APAC への切り替えで、全リージョンを試す |
| datamesh-gangiperformancesuite | 負荷テストツールの追加 (監視、シナリオ、日英の切り替え、Keycloak ログイン) |
| quarkusdroneshop-ansible | gangi のステージ、OpenMetadata の登録、バックアップと自動復元、システム画面の権限、データ初期化 |

## 構築の順番への追加

- `openmetadata` (DB の復元を含む) → `openmetadata-register` → `console`
- 構築のあとに手動で実行するもの: `script/data-reset-setup.sh --apply` (合言葉の入力が必要)

## バックアップ

`backup-dh-export/<日時>/` に保存し、構築と復元は、成功した最新の分を使う。2026-12-28 の分は、全部の段階が成功した。

## 未確認

- データの初期化は、試行も含めて実行していない。
- `openmetadata-register` は、実際の OpenMetadata では実行していない。
- バックアップからの復元は、今回の分では試していない。
- 注文ボードの 30 秒で消える動きは、テストで確認した。配備した画面では未確認。
