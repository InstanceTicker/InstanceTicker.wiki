# カスタムCSS
- 味が3種類あります。

***

## バニラ仕様用の「バニラ味」
### 手順
- CSP に対策できず破れた鯖缶たちに用意された方法です。
- いわゆる初心者向けです。
- masto.host や free.m.to や hostdon.jp をお使いの方用でもあります。
1. 管理権限を持ったアカウントで Mastodon にアクセスする。
2. 管理(ダッシュボード) → 「サイト設定」一番下の「カスタムCSS」欄にいきます。
3. [ここでCSS](https://wee.jp/css/html#vanilla)を「カスタムCSS」欄にコピペして下さい。
### 利点と欠点
- スマホブラウザに対応します。
- 自動更新しないので、定期的なコピペを要します。

## 配信されている CSS を読み込む玄人志向な「ゴマ味」
- **CSP (Content Security Policy) にひっかかると反映しませんので各自で解決下さい。**
- 以下のいずれかの方法があります。

### 「カスタムCSS」内に＜style＞～＜/style＞に入れる場合。
- `@import url("https://wee.jp/css/InstanceTicker.css");`

### ＜head＞～＜/head＞ に入れる場合。
- `<link rel="stylesheet" media="all" href="https://wee.jp/css/InstanceTicker.css">`

## 利点と欠点
- **CSP (Content Security Policy) にひっかかると反映しませんので各自で解決下さい。**（大事なことなので二回言います）
- スマホブラウザに対応します。
- リアルタイムで更新されますが、開発者が意図せず表示されない危険もありますが、その責任は負いません。

***

## ユーザースクリプト（user.js）な「抹茶味」
### 手順
1. Tampermonkey 推奨です。
- Chrome, Chromium, Vivaldi: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- Firefox: [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- Safari: [Tampermonkey](http://tampermonkey.net/?browser=safari)
- Microsoft Edge: [Tampermonkey](https://www.microsoft.com/store/p/tampermonkey/9nblggh5162s)
- Opera: [Tampermonkey](https://addons.opera.com/extensions/details/tampermonkey-beta/)
2. Tampermonkey を入れたら
3. [ここにアクセスすると](https://github.com/weepjp/InstanceTicker/raw/master/MastodonInstanceTicker.user.js)、インストールボタンが出現するので、それを押下して下さい。

### もしも、お使いのインスタンスに対応していない場合
- 各自で Tampermonkey の編集画面で
- `// @match        https://example.com/*`
- とか
- `// @match        https://mstdn.example.net/*`
- と、追加して設定して対応できます。

## 利点と欠点
- ブラウザの拡張ありきなので、互換性はマチマチかも知れません。
- - おそらくスマホブラウザ向けではない。
- - お使いの機種環境によってはうまくいかない場合もあります。

***
