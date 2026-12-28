# 工場デモの設計資料

要件の正は [要件定義書](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/request.md) (非公開のリポジトリ) です。構成と状況は [工場デモ](../factory-demo.md) を参照してください。

| 文書 | 内容 |
|---|---|
| [設計書](design.md) | 段階1を中心にした全体の設計 |
| [ファサードと変換ルール](facade-conversion.md) | 2 本の製造ラインと、設備の形式への変換 |
| [工場クラスタ F への切り替え](factory-f-cutover.md) | 模擬工場から F への切り替え |
| [IF 項目と模擬・実機の切り替え](../factory-interface.md) | 工場との IF |
| [デモの台本](https://github.com/nmushino/quarkus-droneshop-demo-edge/blob/main/doc/demo-scenario.md) (非公開のリポジトリ) | 当日の進行 |
| [アプリごとの設計](apps/00-common.md) | 共通事項と、各アプリの設計 |
| [画面案](mockup/homeoffice-design.html) | バックオフィスの画面の案 |
| [業務シナリオと状態遷移](01-scenario-and-states.md)、[IF とデータ契約](02-interfaces-and-contracts.md) | 要件定義の前の下書き。今の正は要件定義書と設計書です |
