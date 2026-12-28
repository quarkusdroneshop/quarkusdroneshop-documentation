# QuarkusDroneShop 操作マニュアル

画面の操作と、その裏で動くマイクロサービスの説明です。2026-12-26 時点のコードをもとにしています。

## 目次

| 章 | 画面 (サービス) | 使う人 |
|---|---|---|
| [1. ショップ](01-shop.md) | quarkusdroneshop-web | お客様 |
| [2. 会場の QR コード注文](02-audience.md) | quarkusdroneshop-web | 進行者、観客 |
| [3. 生産管理](03-production-control.md) | quarkusdroneshop-production-control | 生産の担当者 |
| [4. バックオフィス](04-homeoffice.md) | quarkusdroneshop-homeoffice-ui、homecustomer-ui | 本部の担当者 |
| [5. マイクロサービス一覧](05-services.md) | 全サービス (画面のないものを含む) | 全員 |
| [アプリのリリース方法](../release.md) | 全サービス | 開発者、運用者 |

Datamesh Console、Developer Hub、OpenMetadata など、データメッシュ基盤側の画面は、このマニュアルの対象外です。

## 画面の URL

URL は `https://<Route 名>-quarkusdroneshop-demo.apps.<クラスタのドメイン>` の形です。クラスタのドメインは環境ごとに変わるので、`oc get route -n quarkusdroneshop-demo` で確認してください。

| 画面 | サイト | Route 名 | パス | ログイン |
|---|---|---|---|---|
| ショップ、見積り、リワード | A | `web` | `/`、`/configure`、`/rewards` | 不要 |
| 会場の注文状況、観客の注文 | A | `web` (観客用の公開 URL は `web-audience`) | `/audience/board`、`/audience` | 不要 (受付の操作はトークン) |
| 生産管理 | B | `production-control` | `/admin`、`/admin/matrix` | 必要 (Keycloak の `operator` ロール) |
| バックオフィス | C | `homeoffice-ui` | `/` | 不要 |
| 顧客プロファイル | C | `homecustomer-ui` | `/` | 不要 |

## デモの基本の流れ

1. お客様がショップか見積り画面で注文する ([1章](01-shop.md))
2. 生産管理が在庫を引き当て、製造の予定を立てる ([3章](03-production-control.md))
3. 工場 (模擬) が製造し、状況がショップの「注文状況」に出る
4. 本部がダッシュボードと注文ボードで状況を見る ([4章](04-homeoffice.md))
5. 在庫が減ったら、本部が在庫管理の画面で補充する

## 画面キャプチャーについて

撮った場所は、画面によって違います。

| 画像 | 撮った場所と日付 |
|---|---|
| バックオフィス (`ho-*`)、ショップのトップ、商品一覧、購入履歴 (`web-01`、`web-03`、`web-09`) | 実際のクラスタ (2026-12-28) |
| それ以外のショップと会場の画面 (`web-*`)、生産管理 (`pc-*`) | 手元の開発環境 (2026-12-26)。URL は `localhost` です |
| 顧客プロファイル (`hc-*`) | 手元でのビルド (2026-12-28)。データは空です |

- クラスタの設定の画面のドメインは、例の値に置き換えています。
- 生産管理の画像は、2026-12-27 より前のものです。部品・対応表・在庫のタブなど、今の画面と違います。ログインを省いた開発モードで撮りました。
- 見積り、リワード、会場の注文は、設定で有効にする機能です。有効でないクラスタには表示されません。
