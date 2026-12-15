# quarkusdroneshop-homecustomer-ui: 変更の記録 (2026-12-08 〜 2026-12-15)

顧客向けの UI (C サイト)。12/14 に新規作成。

出典: このリポジトリのコミット履歴 (2026-12-07 以降、マージコミットを除く)。時刻は、クラスターの表示が UTC、日本時間は UTC+9。

## 主な変更

- 12/14: 初回コミット。`catalog-info.yaml` と TechDocs を追加。

## 運用上の注意

- C サイトのアプリ・Developer Hub の取得対象への追加は、ansible 側 (`292223c`)。Pipeline / PVC / ArgoCD Application は、tekton-pipelines 側 (`0c4983e`)。
- C サイトへの実際の反映と、Developer Hub への登録は、承認を取ってから行う (このリポジトリのコミットだけでは、クラスターには反映されない)。

## コミット一覧

| 日付 | コミット | 内容 |
|---|---|---|
| 12/14 | `f58c3d1` | 初回コミット: quarkusdroneshop-homecustomer-ui |
| 12/14 | `1c8aae3` | catalog-info.yaml と TechDocs を追加 |

## 関連

- 全体のまとめ: [README.md](README.md)
