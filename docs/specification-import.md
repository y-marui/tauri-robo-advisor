---
description: "仕様の一部（索引）。取得方法の一覧と取り込みの方針を示し、表の取り込み・証券会社の出力・各取引所の残高の取り込みの詳細を分けたファイルへ案内する"
---
# Specification: Import and Acquisition

[specification.md](specification.md) の一部。取得方法の一覧と取り込みの方針を置き、詳細は次のファイルに分けた。

| ファイル | 内容 |
|---|---|
| [specification-import-table.md](specification-import-table.md) | 表の取り込み（Table Import）、証券会社の出力（Brokerage Exports） |
| [specification-import-bitflyer.md](specification-import-bitflyer.md) | bitFlyer の残高、価格ページからの価格、画面での対応づけ・統合・分割 |
| [specification-import-exchanges.md](specification-import-exchanges.md) | Coincheck・GMO コイン・Binance の残高、更新先の口座の記憶 |

## Acquisition Methods

| 対象 | 方式 | 状況 |
|---|---|---|
| 全口座共通 | 手入力（「全レコード」タブで編集） | 基本の方式 |
| 表形式の取り込み | CSV ファイル、または画面の保有一覧をコピーして貼り付けたテキスト（タブ区切り）。取り込むたびに列の対応づけ（名称・評価額・数量など）を画面で指定し、取得元ごとに保存して次回から使う。文字コードは Shift-JIS と UTF-8 を自動判別する | 実装済み（[Table Import](specification-import-table.md)） |
| bitFlyer | REST API。API キーは OS のキーチェーンに保存する | 残高取得は実装済み（[bitFlyer](specification-import-bitflyer.md)）。証拠金の取得は未実装 |
| Coincheck | REST API。API キーは OS のキーチェーンに保存する | 残高取得は実装済み（[取引所の残高](specification-import-exchanges.md)）。実サービスでの確認は未了 |
| GMO コイン | REST API。API キーは OS のキーチェーンに保存する | 残高取得は実装済み（[取引所の残高](specification-import-exchanges.md)）。実サービスでの確認は未了 |
| Binance | REST API。API キーは OS のキーチェーンに保存する | 残高取得は実装済み（[取引所の残高](specification-import-exchanges.md)）。Binance Japan のキーがグローバル版の API で使えることは未確認の前提。実サービスでの確認は未了 |
| ブラウザ拡張 | ログイン済みのブラウザで資産ページを読み取り、ローカルのアプリへ渡す | 将来の選択肢。必要になった時点で設計する |

証券会社ごとの専用パーサーは作らない。会社ごとに形式が違い、版によって変わり、公開された仕様もないため、列の対応づけを利用者が指定する汎用の取り込みにする。例外として、実際のページの構造を確認した**組み込みのレシピ（プリセット）**を、コードではなくデータとして出荷する（[specification-recipes.md](specification-recipes.md) の「Fetch Recipes」）。取り込んだ名称は、商品の別名として保存する。未登録の名称は、利用者が既存の商品へ割り当てるか、新しい商品として登録する。名称の自動推測はしない。
