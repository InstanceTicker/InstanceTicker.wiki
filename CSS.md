# カスタムCSS
- 味が3種類あります。

## バニラ仕様用の「バニラ味」

- CSP に対策できず破れた鯖缶たちに用意された方法です。
- いわゆる初心者向け。

1. 管理権限を持ったアカウントで Mastodon にアクセスする。
2. 管理(ダッシュボード) → サイト設定 → カスタムCSS に[ここ](https://wee.jp/css/html#vanilla)をコピペする。


## 配信されている CSS を読み込む玄人志向な「ゴマ味」

- **CSP (Content Security Policy) にひっかかると反映しませんので各自で解決下さい。**
1. ＜style＞～＜/style＞に入れる場合。
- - `@import url("https://wee.jp/css/InstanceTicker.css");`
2. ＜head＞～＜/head＞ に入れる場合。
- - `<link rel="stylesheet" media="all" href="https://wee.jp/css/InstanceTicker.css">`


## ユーザースクリプト（user.js）な「抹茶味」
- Tampermonkey 推奨です。
- - Chrome, Chromium, Vivaldi: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- - Firefox: [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- - Safari: [Tampermonkey](http://tampermonkey.net/?browser=safari)
- - Microsoft Edge: [Tampermonkey](https://www.microsoft.com/store/p/tampermonkey/9nblggh5162s)
- - Opera: [Tampermonkey](https://addons.opera.com/extensions/details/tampermonkey-beta/)

1. Tampermonkey を入れたあと、[ここにアクセスして](https://github.com/weepjp/InstanceTicker/raw/master/MastodonInstanceTicker.user.js)、インストールボタンを押下して下さい。
2. もしも、お使いのインスタンスに対応していない場合は、各自で Tampermonkey の編集画面で
- - `// @match        https://example.com/*`
- - `// @match        https://example.net/*`
- と、追加して設定して対応できます。

