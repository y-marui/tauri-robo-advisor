---
description: "仕様の一部。Coincheck・GMO コイン・Binance の残高の取得（API・署名・価格の基準）と、取引所のカードで更新先の口座を覚える規則を定める"
---
# Specification: Coincheck, GMO Coin and Binance Balances

[specification-import.md](specification-import.md) の一部。bitFlyer 以外の取引所の残高の取得と、取引所のカード共通の更新先の口座の記憶を扱う。bitFlyer は [specification-import-bitflyer.md](specification-import-bitflyer.md)。

## Coincheck Balances (#125)

`crates/coincheck` が `GET /api/accounts/balance` で残高を取得し、JPY 建ての保有へ変換する。`crates/bitflyer` と同じ形（`Credentials`、`Transport`、`sign`、`Client`、`Holdings`）で、共通部分の抽出はまだしない。

- API キーには残高を読む権限だけを付ける。第三者の連携サービスの手順は「残高」の権限だけを許可している。公式ページは権限を画面の図でしか示さず、キー作成画面での名称は確認できていない（実サービスで確認したら、ここと画面の案内を直す）。注文・出金などの権限は不要で、クライアントは `GET` しか送らない。IP アドレスでの制限をキーに付けられるので、画面で勧める。
- 署名は `ACCESS-NONCE + URL + 本文` の HMAC-SHA256（16 進）。URL は送るとおりの完全な URL（`https://coincheck.com/api/accounts/balance`）、`GET` の本文は空。ヘッダーは `ACCESS-KEY`、`ACCESS-NONCE`、`ACCESS-SIGNATURE`。
- nonce はミリ秒の時刻で、直前の値より必ず大きくする（時計が戻っても重複しない）。
- 通信は固定の `https://coincheck.com` のみ。リダイレクトは追従せず、タイムアウトと応答サイズの上限を設ける。
- 数量は、通貨ごとの自由な数量に、注文で拘束中の数量（`<通貨>_reserved`）を足したもの（拘束中でも保有である）。貸出（`_lending` など）、借入（`_debt`）、つみたて（`_tsumitate`）は数えない（つみたてが `<通貨>` に含まれるかは公式の記載から確認できていないため、二重に数えないよう外している。実サービスで確認する）。応答が `success: false` のときはエラーにする。
- JPY 以外の通貨は、公開 API の `GET /api/rate/<通貨>_jpy` の販売所レート（`rate`、文字列を十進数として読む）で評価する（認証情報は送らない）。取得した価格は数量と一緒に記録する。残高 0 は除く。JPY の通貨ペアがない通貨（`Invalid pair`: HTTP 400/404、または `success: false`）は、`unpriced` として一覧で返し、保有からは除く。
- 数値は文字列のまま十進数へ変換し、浮動小数点を通さない。
- API キーとシークレットは OS のキーチェーンにだけ保存し（項目名は `coincheck-api-key` / `coincheck-api-secret`）、フロントエンドへは返さない。エラーメッセージや `Debug` 出力にも含めない。
- フロントエンドから呼べるコマンド: `save_coincheck_credentials`、`has_coincheck_credentials`、`delete_coincheck_credentials`、`fetch_coincheck_holdings`。
- 画面は「Coincheck」カード（[ui-design-settings.md](ui-design-settings.md)）。取り込みは bitFlyer と同じ部品（別名の `source` は `coincheck`、名前は通貨コード）で、価格の基準は販売所のレート（`/api/rate/<通貨>_jpy`、#130）だけ。更新先の口座は、取引所ごとに最後に選んだものを覚える（下の Remembered Account）。

## GMO Coin Balances (#126)

`crates/gmocoin` が `GET /private/v1/account/assets` で残高を取得し、JPY 建ての保有へ変換する。`crates/bitflyer`・`crates/coincheck` と同じ形（`Credentials`、`Transport`、`sign`、`Client`、`Holdings`）で、共通部分の抽出は見送った（[architecture.md](architecture.md) の Extraction Policy の Decision）。

- API キーには資産残高を読む権限だけを付ける。キー作成画面での権限の名称は確認できていない（公式ドキュメントは「機能ごとに指定する」とだけ書く。実サービスで確認したら、ここと画面の案内を直す）。注文・入出金は不要で、クライアントは `GET` しか送らない。IP アドレスでの制限をキーに付けられるので、画面で勧める。
- 署名は `API-TIMESTAMP + メソッド + パス + 本文` の HMAC-SHA256（16 進）。パスは `/v1/account/assets`（URL の `/private` を含めない）、`GET` の本文は空。ヘッダーは `API-KEY`、`API-TIMESTAMP`（ミリ秒の UNIX 時間）、`API-SIGN`。タイムスタンプは GMO コインの時計に近ければよく（ずれると ERR-5008 / 5009）、リクエストをまたぐ単調増加は要求されないので、Coincheck の nonce のような状態は持たない。
- 通信は固定の `https://api.coin.z.com` のみ。リダイレクトは追従せず、タイムアウトと応答サイズの上限を設ける。送るリクエストは署名付きの 1 回だけで、公開 API（ティッカー）は使わない。
- 数量は `amount`（残高。注文で拘束中の分を含む）。`available` は出金予定額を除いた値で、評価には使わない。エラーは HTTP 200 のまま `status` が 0 以外で返る（`messages` の `message_code` と `message_string`）ので、それをエラーにする。メッセージは長さを制限し、制御文字を除く。
- 価格の基準（#126 の決定）: 評価は残高の応答の `conversionRate` を使う。公式ドキュメントでは「販売所での売却価格」で、販売所に取り扱いのない銘柄だけ「取引所現物での最終約定価格」である。利用者が実際に売買する価格が販売所の価格なので、これを他の取引所の販売所レート（Coincheck）と同じ基準として採る。公開の `GET /public/v1/ticker` は、公式ドキュメントに販売所の価格を返すという記載がなく（取引所の現物・レバレッジの銘柄名が並ぶ）、販売所の価格として使えると確認できないため使わない（公開 API を認証なしで叩いて、銘柄名と最終価格の形式だけ確認した）。
- 基準は保有ごとに `basis` で持つ。`sales` は販売所の売値、`board` は取引所の最終約定価格。応答の項目には基準がないため、取引所だけの銘柄（`FCR`・`ASTR`・`NAC`・`WILD`。公式の資産銘柄の表で「取引所」と書かれたもの。2026-10-20 確認）の一覧を `crates/gmocoin/src/client.rs` に 1 か所だけ持ち、それ以外は `sales` とする。銘柄が増えたらこの一覧を更新する。画面は `board` の銘柄を名指しして、混ざっていることを必ず知らせる。
- `conversionRate` が 0 または無い銘柄は `unpriced` として一覧で返し、保有からは除く。残高 0 は除く。
- 数値は文字列のまま十進数へ変換し、浮動小数点を通さない。
- API キーとシークレットは OS のキーチェーンにだけ保存し（項目名は `gmocoin-api-key` / `gmocoin-api-secret`）、フロントエンドへは返さない。エラーメッセージや `Debug` 出力にも含めない。
- フロントエンドから呼べるコマンド: `save_gmocoin_credentials`、`has_gmocoin_credentials`、`delete_gmocoin_credentials`、`fetch_gmocoin_holdings`。
- 画面は「GMO Coin」カード（[ui-design-settings.md](ui-design-settings.md)）。取り込みは Coincheck と同じ部品（別名の `source` は `gmocoin`、名前は銘柄コード）。

## Binance Balances (#128)

`crates/binance` が `GET /api/v3/account` で残高を取得し、JPY 建ての保有へ変換する。`crates/gmocoin` などと同じ形（`Credentials`、`Transport`、`sign`、`Client`、`Holdings`）で、共通部分の抽出は見送った（[architecture.md](architecture.md) の Extraction Policy の Decision）。

- **未確認の前提（Binance Japan）**: 対象は Binance Japan の利用者だが、Binance Japan 固有の API 文書とホストは公式には確認できていない（[research-crypto-exchanges.md](research-crypto-exchanges.md)）。利用者の見立て（Binance Japan のキーはグローバル版の API で使える）に基づいて、接続先をグローバル版の `https://api.binance.com` に固定している。ホストの設定項目は作らない。実機で最初に取得したときに、次を確認する: キーが受け入れられるか（拒否されたら Binance のエラー文言が画面に出る）、キー作成画面の権限の名前（読み取り専用にできるか）、IP 制限が必須か。確認できたら、この項と画面の注意を直す。
- API キーは読み取り専用にする（取引・出金などの権限を付けない）。IP アドレスでの制限をキーに付けられるので、画面で勧める。クライアントは `GET` しか送らない。
- 署名は HMAC-SHA256（16 進）。署名対象はクエリ文字列（`omitZeroBalances=true&recvWindow=5000&timestamp=<ミリ秒>`）で、結果を `signature` として末尾に付ける。キーは `X-MBX-APIKEY` ヘッダー。タイムスタンプが Binance の時計から `recvWindow`（5 秒）以上ずれると拒否される（`-1021`）。RSA・Ed25519 は新しい依存が要るため使わない。
- 通信は固定の `https://api.binance.com` のみ。リダイレクトは追従せず、タイムアウトと応答サイズの上限を設ける。送るリクエストは署名付きの `GET /api/v3/account` と、公開の `GET /api/v3/ticker/price`（キーなし。全市場の最終価格のうち、JPY 建てと USDT 建てだけを使う）の 2 つ。円だけの残高なら価格は取らない。
- 数量は `free + locked`（注文で拘束中の分を含む）。0 の残高は除く。エラーは `{"code": …, "msg": …}` で返るので、`code` と `msg` を長さを制限し制御文字を除いて、そのまま画面に出す（キーの拒否の原因が分かるように）。
- 価格の基準（#128 の決定）: Binance の API には販売所のレートがないため、取引所の板の最終取引価格だけを使う。その銘柄の JPY 市場（`<銘柄>JPY`）があればその価格（`basis` は `board`）。なければ `<銘柄>USDT` の価格に `USDTJPY` を掛ける（`basis` は `board_via_usdt`）。どちらもない銘柄、または `USDTJPY` がなくて換算できない銘柄は `unpriced` として返し、保有からは除く。販売所のレートがある取引所（Coincheck・GMO コイン）の価格とは基準が違うので、画面は基準を必ず示し、USDT 経由の銘柄を名指しする。基準は保有ごとに持つ。
- 数値は文字列のまま十進数へ変換し、浮動小数点を通さない。
- API キーとシークレットは OS のキーチェーンにだけ保存し（項目名は `binance-api-key` / `binance-api-secret`）、フロントエンドへは返さない。エラーメッセージや `Debug` 出力にも含めない。
- フロントエンドから呼べるコマンド: `save_binance_credentials`、`has_binance_credentials`、`delete_binance_credentials`、`fetch_binance_holdings`。
- 画面は「Binance」カード（[ui-design-settings.md](ui-design-settings.md)）。取り込みは Coincheck と同じ部品（別名の `source` は `binance`、名前は銘柄コード）。更新先の口座は共有の部品（`src/exchange-account.ts`）で、取引所ごとに最後に選んだものを既定にする。

## Remembered Account for Exchange Cards

bitFlyer、Coincheck、GMO コイン、Binance のカードの「更新先の口座」は、取引所ごとに最後に選んだ口座を覚え、次回（再起動後も）の初期値にする。

- 表示の好みであり、保有データには入れない（スキーマ変更なし）。WebView の `localStorage` に、キー `exchange-account:<取引所>`（`bitflyer`・`coincheck`・`gmocoin`・`binance`）、値は口座 ID で持つ。タブや言語の記憶と同じ方式で、Rust の保存は使わない（この PC の表示の好みだけで、データフォルダが同期されても影響しない）。保存できない環境でも動作は変わらない。
- 覚えた口座が今はない（削除された）ときは無視し、従来の初期値（暗号資産の保有がある口座を先頭にした並びの 1 番目）に戻る。口座の一覧が変わったときも、画面で選んでいる口座を優先し、なければ覚えた口座を使う。
- ブラウザ取得のレシピには適用しない（口座はレシピごとに保存済み）。実装は `src/exchange-account.ts`（3 つのカードで共通）。
