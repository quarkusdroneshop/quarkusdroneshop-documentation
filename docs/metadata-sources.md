# メタデータの正の場所 (原則2)

2026-12-26 時点。リポジトリの定義を読んで書いた。OpenMetadata の中身は、今回は確認していない。

## 考え方

- 正は 1 か所。ほかの場所は写しで、手で直さない。
- 正は git に置く。レビューと履歴が残り、クラスターを作り直しても戻る。
- OpenMetadata は、利用者が探して読む入口にする。写しを集める場所。

## 一覧

「案」は、まだ決めていない提案。

| メタデータ | 今、書いている場所 | 写し | 正の案 | 足りないこと |
|---|---|---|---|---|
| スキーマ (Avro) | 各アプリと `datamesh-dataproducts` の `schema/*.avsc` | Apicurio Registry、OpenMetadata のトピック | git の `.avsc`。実行時の版は Apicurio | 同じスキーマがアプリとデータプロダクトの両方にある場合の、一致の確認 |
| データプロダクトの定義 (入力、出力、チーム、版) | `datamesh-console` の `products.json` | Console の地図、OpenMetadata のデータプロダクト | `products.json` | OpenMetadata へ自動で反映する処理がない |
| アプリの接続 (発行、購読、読み取り) | `products.json` の `apps` | 接続の台帳との突き合わせ | `products.json` (今のまま) | なし |
| 依存関係 (系譜) | Flink の SQL | `datamesh-console` の `lineage.json` (`tools/sql_lineage.py` で生成) | SQL。`lineage.json` は生成物 | 生成し忘れの検査があるかは未確認 |
| データ契約 (SLA、品質、利用条件) | **OpenMetadata** (画面と `script/openmetadata-*.py`)。工場の 8 つは生成スクリプトが ODCS を作る | なし | git の ODCS ファイル。OpenMetadata へは取り込むだけ | 既存の契約の書き出し。工場の契約の取り込み |
| 用語と関係 (オントロジー) | **OpenMetadata** の用語集。工場の分は登録スクリプト | Console の AI チャット画面が参照 | git の定義ファイル | 既存の用語の書き出し |
| 品質テストと結果 | テストの定義はスクリプトと画面、結果は OpenMetadata | Console の表示 | 定義は git、結果は OpenMetadata | 画面で足したテストは、作り直しで消える |

「契約」と「用語」は、今は OpenMetadata が唯一の場所。クラスターを作り直すと、DB のバックアップから戻すしかない。

## 決定 (2026-12-26)

1. データ契約と用語の正は git に移す。OpenMetadata は取り込んだ写しにし、画面では直接編集しない。
2. `products.json` は正のまま使う。

## 進め方

1. (済) OpenMetadata の契約と用語を、git に書き出す (`openmetadata-export-metadata.py`)。
2. (済) 工場の契約に、利用条件とアクセス方針を足す。
3. リリースのときに、`products.json` と契約を OpenMetadata へ反映する処理を足す。
4. 差分の表示と反映は `openmetadata-apply-metadata.py` で行う (削除、所有者、タグは反映しない)。契約の上書きは実際の環境で確認した。作成と用語の反映は未確認。
