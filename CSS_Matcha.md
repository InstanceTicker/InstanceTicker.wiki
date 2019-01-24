# ユーザースクリプト（user.js）な「抹茶味」

***

## 手順
1. Tampermonkey 推奨です。
- Chrome, Chromium, Vivaldi: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- Firefox: [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- Safari: [Tampermonkey](http://tampermonkey.net/?browser=safari)
- Microsoft Edge: [Tampermonkey](https://www.microsoft.com/store/p/tampermonkey/9nblggh5162s)
- Opera: [Tampermonkey](https://addons.opera.com/extensions/details/tampermonkey-beta/)
2. Tampermonkey を入れたら
3. [ここにアクセスすると](https://github.com/weepjp/InstanceTicker/raw/master/MastodonInstanceTicker.user.js)、インストールボタンが出現するので、それを押下して下さい。

## もしも、お使いのインスタンスに対応していない場合
- 各自で Tampermonkey の編集画面で
```javascript
// @match        https://example.com/*
```
- とか
```javascript
// @match        https://mstdn.example.net/*
```
- とか
```javascript
// @match        https://*.example.net/*
```
- と、言う感じにお使いのインスタンスに合わせた設定をして下さい。

## 利点と欠点
- ブラウザの拡張ありきなので、互換性はマチマチかも知れません。
- - おそらくスマホブラウザ向けではない。
- - お使いの機種環境によってはうまくいかない場合もあります。

***

# 味の由来
- `@match` から、Matcha にした。
- それ以外、特に抹茶要素はない。