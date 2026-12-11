---
description: "ファイル単位の役割と依存先の一覧（フロントエンド・バックエンド・ドメイン・docs）。作業のたびに追記して更新する"
---
# File Map

_最終更新: 2026-12-11_

## Frontend

| ファイル | 役割 | 主な依存先 |
|---|---|---|
| `index.html` | HTML のエントリ | `src/main.ts`, `src/styles.css` |
| `src/main.ts` | アプリの起点。状態の保持、言語の切り替え、タブとパネルの組み立て | `src/api.ts`, `src/views/*` |
| `src/views/account-strategy.ts` | 設定の口座の「戦略」（ポートフォリオに従う / 商品と比率を指定）の編集（下書きを整合したときだけ保存） | `src/views/accounts.ts`, `src/strategy-draft.ts`, `src/types.ts` |
| `src/strategy-draft.ts` | 戦略の下書きの検証（商品あり・比率は全部空欄か全部入力・正の数）。保存の可否と理由を返す | `src/decimal.ts` |
| `src/api.ts` | Rust のコマンドの呼び出しをすべてここに集める（`get_portfolio`、`apply_portfolio_edit`、`get_overview`、`get_account_balance`、`suggest_rebalance` ほか、取引所・取り込み・ブラウザ・エクスポートなど） | `@tauri-apps/api/core` |
| `src/types.ts` | Rust の JSON に対応する型（金額は十進数の文字列） | — |
| `src/decimal.ts` | 十進数の文字列の変換（％ ↔ 小数、桁区切り表示）。浮動小数点を使わない | — |
| `src/i18n.ts` | 画面の文言（英語がキー、日本語は翻訳） | — |
| `src/panel.ts`, `src/fields.ts`, `src/dom.ts` | パネルの描画、入力部品、DOM の補助 | `src/i18n.ts` |
| `src/views/holdings-table.ts` | 保有タブの表。カテゴリ別・口座別・種別ごとの一覧と種別での絞り込み、グループとカテゴリの小計（表示だけ。編集は全レコードのカード） | `src/panel.ts`, `src/views/groups.ts` |
| `src/views/account-types.ts` | 設定タブの「口座の種類」カード。標準の種別の売却可と、追加した種別の編集 | `src/panel.ts`, `src/fields.ts` |
| `src/views/records.ts` | 「全レコード」タブ。商品とレコード（口座・商品・種別）の編集、レコードと商品の追加、商品名の絞り込み | `src/panel.ts`, `src/fields.ts`, `src/views/holdings-table.ts`（`priceText`）, `src/views/merge-split.ts`, `src/views/bulk-category.ts` |
| `src/views/groups.ts` | グループのカード（追加・名前の変更・削除）と、グループの表示の順序・名前の補助 | `src/panel.ts`, `src/fields.ts` |
| `src/views/import-steps.ts` | 取り込みタブの、組み込みのレシピで取り込む手順（済・未） | `src/panel.ts` |
| `src/views/rebalance.ts` | 「リバランス」タブ。先頭の「すべて」（全口座をまたぐ提案）と口座ごとのタブ。どちらも保有している商品の一覧（売買に加えるチェック、表示の切り替え、記録の比率の編集、口座の売却可と丸め単位。「すべて」は口座の列つきの 1 つの表）を同じ部品で出し、提案の結果があるときは「増減」「実行後」の列を足す | `src/account-products.ts`, `src/rebalance-selection.ts`, `src/rebalance-choices.ts`, `src/product-shares.ts`, `src/views/suggestion.ts`, `src/types.ts` |
| `src/product-shares.ts` | 記録の比率（重み。モードごと、タブごと、記録ごと。設定がなければ 1）の読み出し（テストあり） | `src/types.ts` |
| `src/account-products.ts` | 口座の商品一覧の行とグループの組み立て（数字は Rust の `AccountBalance`。提案の売買を（口座, 商品）で引く補助と、種別ごとの売りの行 `slotTrade` を含む。テストあり） | `src/types.ts` |
| `src/rebalance-choices.ts` | 各タブで最後に選んだ「配り方」と、商品一覧の「すべて表示 / 売買に加えるものだけ」の保存と復元（`localStorage`。保存できなくても動く。テストあり） | `src/exchange-account.ts` |
| `src/rebalance-selection.ts` | 売買に加える商品の選択（すべて選択・解除・切り替え。`excluded` / `excluded_all` の裏返し。テストあり） | — |
| `src/views/suggestion.ts` | 提案の入力欄（種類、配り方、金額）と結果（要約・注記・カテゴリの表）の表示。商品ごとの増減は商品一覧に渡す（全タブで共有） | `src/api.ts` |
| `src/views/bitflyer.ts` | bitFlyer のカード。キーの保存・削除、残高の取得と対応づけ、保有の置き換え | `src/api.ts`, `src/exchange-account.ts`, `src/views/import-plan.ts` |
| `src/views/browser-controls.ts` | ブラウザの選択・プロファイルのフォルダ・開く・閉じる（「ブラウザで取得」と取得レシピで共有。最後の選択を初期値にする） | `src/api.ts`, `src/browser-defaults.ts` |
| `src/views/browser-fetch.ts` | 「ブラウザで取得」。ページと表の選択（ブラウザの起動は `browser-controls.ts`） | `src/api.ts`, `src/views/browser-controls.ts` |
| `src/views/data-folder.ts` | データの保存場所のカードと、同期に関する知らせ | `src/api.ts` |
| `src/views/recipes.ts` | 取得レシピのカード（サイトごとの一覧、取得、口座の変更、ログインのページ、リンクの選択、反映） | `src/api.ts`, `src/recipe-groups.ts`, `src/views/browser-controls.ts`, `src/views/import-plan.ts`, `src/views/skipped.ts` |
| `src/views/coincheck.ts` | Coincheck のカード。キーの保存・削除、残高の取得と対応づけ、保有の置き換え | `src/api.ts`, `src/exchange-account.ts`, `src/views/import-plan.ts` |
| `src/views/gmocoin.ts` | GMO コインのカード。Coincheck と同じ流れで、価格の基準（販売所 / 取引所の最終価格）の注意を出す | `src/api.ts`, `src/exchange-account.ts`, `src/views/import-plan.ts` |
| `src/views/binance.ts` | Binance のカード。Coincheck と同じ流れで、Binance Japan の前提（未確認）と価格の基準（JPY 市場 / USDT 経由）の注意を出す | `src/api.ts`, `src/exchange-account.ts`, `src/views/import-plan.ts` |
| `src/recipe-groups.ts` | 取得レシピのカードの純粋な補助（表示名、サイトごとの分け方、ログインが要るサイトの判定） | `src/i18n.ts`, `src/types.ts` |
| `src/views/table-import.ts` | 表の取り込みのカード（ファイル・貼り付け・列の指定・保存） | `src/api.ts`, `src/views/import-plan.ts`, `src/views/browser-fetch.ts`, `src/views/skipped.ts` |
| `src/views/import-plan.ts` | 取り込み結果の表示（対応づけ・別名の追加と解除・保有の置き換え）。bitFlyer・Coincheck・GMO コイン・Binance・取得レシピと表の取り込みで共有 | `src/link-hints.ts`, `src/views/differences.ts`, `src/views/labels.ts`, `src/decimal.ts`, `src/panel.ts` |
| `src/views/differences.ts` | 評価額が 数量 × 価格 と合わない行の文面 | `src/decimal.ts` |
| `src/views/*.ts` | 上にないもの: カテゴリ・口座・設定・全体のバランス（グラフ）の各パネル、不備の表示、補助（`skipped.ts`、`labels.ts`、`merge-split.ts`、`bulk-category.ts`） | `src/panel.ts`, `src/fields.ts` |
| `src/link-hints.ts`, `src/exchange-account.ts`, `src/browser-defaults.ts`, `src/sortable.ts`, `src/reorder.ts` | 対応づけの候補、取引所のカードの更新先の口座の記憶、初期値のブラウザ、並べ替え（テストあり） | `src/types.ts`, `src/dom.ts` |
| `src/*.test.ts` | Node の組み込みテストランナーによる単体テスト（`npm test`） | — |
| `src/styles.css` | スタイル | — |

## Backend

| ファイル | 役割 | 主な依存先 |
|---|---|---|
| `src-tauri/src/main.rs` | デスクトップのエントリ | `src-tauri/src/lib.rs` |
| `src-tauri/src/lib.rs` | Tauri のセットアップ（`tauri-plugin-window-state` を含む）、`propose_rebalance`（`crates/rebalance` への薄い委譲。フロントエンドは使わない）、ポートフォリオ（`get_portfolio`、`apply_portfolio_edit`、`get_overview`、`get_account_balance`、`suggest_rebalance`）と bitFlyer・Coincheck・GMO コイン・Binance 関連のコマンド | `tauri`, `crates/rebalance`, `crates/bitflyer`, `app_state.rs`, `secrets.rs` |
| `src-tauri/src/store.rs` | ポートフォリオ JSON の読み書き（一時ファイル → 同期 → 置き換え、権限 0600、サイズ上限） | `crates/portfolio` |
| `src-tauri/src/app_state.rs` | メモリ上のポートフォリオ。編集を検証・保存してから反映する | `store.rs`, `crates/portfolio` |
| `src-tauri/src/browser_session.rs` | 専用ブラウザの接続先と、取得した表（とカード一覧）の保持。ページはホストとタイトルだけ返す。つなげた表の各表の位置とタイトル（`Section`）も返す。終了時に閉じる | `crates/browser`, `crates/tabular` |
| `src-tauri/src/browser_settings.rs` | 最後に使ったブラウザの種類とプロファイルのフォルダ（ローカルの `browser-settings.json`。ポートフォリオのデータには入れない） | — |
| `src-tauri/src/data_folder.rs` | 保存先のフォルダの選択（ポインタファイル）、競合のコピーと未ダウンロードの検出、iCloud Drive のフォルダ | — |
| `src-tauri/src/secrets.rs` | OS キーチェーンへの API キーの保存・読み出し・削除と入力検証 | `keyring`, `crates/bitflyer`, `crates/coincheck`, `crates/gmocoin`, `crates/binance` |
| `src-tauri/tauri.conf.json` | アプリ設定 | — |
| `src-tauri/capabilities/default.json` | 権限定義 | — |

## Domain

| ファイル | 役割 | 主な依存先 |
|---|---|---|
| `Cargo.toml` | Cargo ワークスペース定義と共通のパッケージ情報 | — |
| `crates/rebalance/src/lib.rs` | リバランス計算 `propose`、入力検証、テスト | `rust_decimal`, `serde`, `thiserror` |
| `crates/bitflyer/src/client.rs` | `Client`：残高取得、JPY 評価、署名付きリクエスト生成 | `transport.rs`, `model.rs`, `sign.rs`, `rebalance` |
| `crates/bitflyer/src/page_prices.rs` | 価格ページの表を通貨ごとの円の価格に読む（`PagePrices`）。`Client::holdings_with_page_prices` が使う | `rust_decimal` |
| `crates/bitflyer/src/transport.rs` | `Transport` トレイトと HTTPS 実装（リダイレクトなし・サイズ上限） | `reqwest` |
| `crates/bitflyer/src/model.rs` | 応答の解析と検証（通貨コード・金額・エラーメッセージ） | `serde_json`, `rust_decimal` |
| `crates/bitflyer/src/sign.rs` | HMAC-SHA256 署名 | `hmac`, `sha2` |
| `crates/bitflyer/src/credentials.rs` | 値を表示しない認証情報の型 | — |
| `crates/bitflyer/src/error.rs` | 認証情報を含まないエラー型 | `thiserror` |
| `crates/coincheck/src/client.rs` | `Client`：残高取得、JPY 評価（販売所のレート `/api/rate/<通貨>_jpy`、#130）、単調増加の nonce、署名付きリクエスト生成 | `transport.rs`, `model.rs`, `sign.rs` |
| `crates/coincheck/src/transport.rs` | `Transport` トレイトと HTTPS 実装（リダイレクトなし・サイズ上限） | `reqwest` |
| `crates/coincheck/src/model.rs` | 応答の解析と検証（通貨コード・金額・エラーメッセージ） | `serde_json`, `rust_decimal` |
| `crates/coincheck/src/sign.rs` | HMAC-SHA256 署名（nonce + URL + 本文） | `hmac`, `sha2` |
| `crates/coincheck/src/credentials.rs` | 値を表示しない認証情報の型 | — |
| `crates/coincheck/src/error.rs` | 認証情報を含まないエラー型 | `thiserror` |
| `crates/gmocoin/src/client.rs` | `Client`：資産残高の取得（1 回の署名付き GET）、JPY 評価（残高の応答の円転レート）、価格の基準（販売所 / 取引所の最終価格） | `transport.rs`, `model.rs`, `sign.rs` |
| `crates/gmocoin/src/transport.rs` | `Transport` トレイトと HTTPS 実装（固定ホスト `api.coin.z.com`・リダイレクトなし・サイズ上限） | `reqwest` |
| `crates/gmocoin/src/model.rs` | 応答の解析と検証（銘柄・金額・`status` のエラー） | `serde_json`, `rust_decimal` |
| `crates/gmocoin/src/sign.rs` | HMAC-SHA256 署名（時刻 + メソッド + パス + 本文） | `hmac`, `sha2` |
| `crates/gmocoin/src/credentials.rs` | 値を表示しない認証情報の型 | — |
| `crates/gmocoin/src/error.rs` | 認証情報を含まないエラー型 | `thiserror` |
| `crates/binance/src/client.rs` | `Client`：残高の取得（署名付き GET 1 回）と公開価格の取得、JPY 評価（JPY 市場、なければ USDT 市場 × USDTJPY）、価格の基準 | `transport.rs`, `model.rs`, `sign.rs` |
| `crates/binance/src/transport.rs` | `Transport` トレイトと HTTPS 実装（固定ホスト `api.binance.com`・リダイレクトなし・サイズ上限） | `reqwest` |
| `crates/binance/src/model.rs` | 応答の解析と検証（銘柄・金額・価格・`code` / `msg` のエラー） | `serde_json`, `rust_decimal` |
| `crates/binance/src/sign.rs` | HMAC-SHA256 署名（クエリ文字列） | `hmac`, `sha2` |
| `crates/binance/src/credentials.rs` | 値を表示しない認証情報の型 | — |
| `crates/binance/src/error.rs` | 認証情報を含まないエラー型 | `thiserror` |
| `crates/portfolio/src/model.rs` | データ型（`Portfolio`、`Group`、`Category`、`Product`、`Account`、`Holding`、`Settings` など）とスキーマのバージョン | `rust_decimal`, `serde` |
| `crates/portfolio/src/edit.rs` | `Edit` と `Portfolio::apply`（検証してから変更し、ID を採番する） | `validate.rs` |
| `crates/portfolio/src/validate.rs` | 入力の検査、`validate_integrity`（読み込み時の整合性）、`issues`（提案をブロックする不備） | `error.rs` |
| `crates/portfolio/src/error.rs` | `Error` と `Issue` | `thiserror` |
| `crates/suggest/src/engine.rs` | 評価額の換算、4 つのモード（1 口座または全口座）、2 つの配り方（ポートフォリオに従う / 商品の比率でカテゴリをまたいで配る）、口座への配り、結果の組み立て | `fill.rs`, `round.rs`, `portfolio` |
| `crates/suggest/src/overview.rs` | グループごと（目標はカテゴリの合計）、カテゴリごと、保有ごと、種別ごとの評価額、現在・目標の比率と差（グラフと一覧用。目標が未完成でも計算できる） | `engine.rs`, `portfolio` |
| `crates/suggest/src/account_balance.rs` | 口座内の商品バランス（商品ごとの現在額とカテゴリの合計。種別ごとの現在額つき） | `engine.rs`, `portfolio` |
| `crates/suggest/src/strategy.rs` | 商品と比率を指定した口座（戦略）の提案（4 つのモード）と、指定商品の比率に対する口座内バランス | `fill.rs`, `round.rs`, `engine.rs`, `portfolio` |
| `crates/suggest/src/account_level_tests.rs` | 水位の数え方（口座のタブは自分の保有と比率、「すべて」は全口座）のテスト | `engine.rs`, `portfolio` |
| `crates/suggest/src/split.rs` | 売りを種別のレコードに割り振る最後の手順（NISA 系は最後。丸め単位を守り、合計を保つ）と、口座の残高用の種別ごとの現在額 | `engine.rs`, `portfolio` |
| `crates/suggest/src/fill.rs` | 水位配分（目標を最も下回るものから足す。売りは符号を反転して同じ関数を使う） | `rust_decimal` |
| `crates/suggest/src/round.rs` | 丸め単位への丸め（合計を保つ最大剰余法。上限つき） | `rust_decimal` |
| `crates/suggest/src/types.rs`, `error.rs` | `Mode`、`Method`、`Request`、`Suggestion`、`Note`、`Error` | `portfolio` |
| `crates/browser/src/detect.rs` | Chrome・Edge・Brave のインストール先の検出（OS ごとの標準の場所） | — |
| `crates/browser/src/launch.rs` | 専用プロファイルでの起動と、`DevToolsActivePort` の読み取り。動作中のブラウザは再利用する | — |
| `crates/browser/src/cards.rs`, `crates/browser/js/read_cards.js` | 見出しの下のカードを行の組として読む固定の読み取り専用スクリプトと、返り値の検査・上限（Node のテストは `read_cards.test.mjs`） | — |
| `crates/browser/src/cdp.rs` | DevTools プロトコルの最小のクライアント（ページ一覧、接続、読み取り専用のスクリプト実行、終了） | `tungstenite` |
| `crates/browser/src/links.rs` | リンクをたどる規則（押してよいリンク、行き先の参照、安全な文字列の受け渡し） | — |
| `crates/tabular/src/decode.rs` | バイト列の文字コード判別（UTF-8 か Shift-JIS）。バイナリは拒否する | `encoding_rs` |
| `crates/tabular/src/parse.rs` | CSV・タブ区切りの解析（引用符、サイズの上限） | — |
| `crates/tabular/src/mapping.rs` | 名前・評価額の列の選択と、金額の読み取り。読めない行は理由つきで返す | `rust_decimal` |
| `crates/portfolio/src/presets.rs` | 組み込みのレシピ（プリセット）のデータ。口座を渡すレシピの定義（SBI の表タイトルと種別の規則 `types` を含む）と、レシピが指すプリセットの定義を返す `Recipe::effective`、表のタイトルから種別を引く `Recipe::type_of_title` | `portfolio` |
| `crates/portfolio/src/import.rs` | 取り込んだ行を別名で商品へ対応づける（`plan_import`。商品と種別の組ごと） | `portfolio` |
| `crates/export/src/lib.rs` | 保有・カテゴリ・商品・別名・商品の持ち方・口座・設定の CSV、全データの JSON、README の生成 | `portfolio` |
| `crates/export/src/csv.rs` | CSV の書き出し（BOM、CRLF、引用、数式の無効化） | — |
| `src-tauri/src/exporter.rs` | 新しいフォルダへの書き込み、UTC の日時の文字列 | `crates/export` |
| `crates/portfolio/src/valuation.rs` | 金額の JPY への換算（JPY と USD） | — |

## Docs

| ファイル | 役割 |
|---|---|
| `docs/specification.md` | 仕様の索引（状態・範囲・データフロー・制約）。詳細は次のファイル |
| `docs/specification-import.md` | 取得方法の一覧と取り込みの方針（詳細は次の 3 ファイル） |
| `docs/specification-import-table.md` | 表の取り込み、証券会社の出力 |
| `docs/specification-import-bitflyer.md` | bitFlyer の残高、価格ページからの価格、画面での対応づけ・統合・分割 |
| `docs/specification-import-exchanges.md` | Coincheck・GMO コイン・Binance の残高、更新先の口座の記憶 |
| `docs/specification-browser.md` | ブラウザで取得（Browser Fetch） |
| `docs/specification-recipes.md` | 取得レシピ（リンクのたどり方、メニューのクリック、表の選び方） |
| `docs/specification-presets.md` | 組み込みのレシピ（プリセット）、ログインのページ、結果の反映 |
| `docs/specification-suggestions.md` | リバランスの計算、提案モード、計算の詳細 |
| `docs/specification-suggestions-accounts.md` | 「すべて」のタブ、口座の戦略、口座タブの提案 |
| `docs/specification-data.md` | ポートフォリオのモデル、口座 |
| `docs/specification-storage.md` | 保存、エクスポート |
| `docs/specification-data-versions.md` | スキーマのバージョン 22 以下の経緯 |
| `docs/ui-design.md` | UI 設計（原則、ダッシュボードのレイアウト、各タブのパネル） |
| `docs/ui-design-settings.md` | 設定タブのカード（取引所、表の取り込み、ブラウザで取得、取得レシピ）、取引所カードの口座の記憶、取り込みの対応づけの画面 |
| `docs/ui-design-settings-data.md` | 設定タブのカード（保存先、Records、Groups）、Settings Tab、Accounts |
| `docs/design-constraints.md` | Design Constraints・Tauri Notes・CI コマンド・ライセンス・技術スタックの全文（`AI_CONTEXT.md` に要点） |
