# ユーザースクリプト（user.js）な「抹茶味」

***
## 種類
- 当記事 - Mastodon のみ対応
- [DXユーザースクリプト](CSS_Matcha_DX) - Mastodon, Misskey 対応版。
- [FEユーザースクリプト](CSS_Matcha_FE) - Pleroma 対応版。
***

## 手順
- [Tampermonkey](https://tampermonkey.net/) 推奨です。
- - Chrome, Chromium, Vivaldi: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- - Firefox: [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- - Safari: [Tampermonkey](http://tampermonkey.net/?browser=safari)
- - Microsoft Edge: [Tampermonkey](https://www.microsoft.com/store/p/tampermonkey/9nblggh5162s)
- - Opera: [Tampermonkey](https://addons.opera.com/extensions/details/tampermonkey-beta/)

- ブラウザの拡張機能(アドオン)に 
[Tampermonkey](https://tampermonkey.net/) を、入れることができたら・・・
- - PHP版(リアルタイムに更新されます):
- - - [Type-0 (インストール)](https://wee.jp/userjs/0.user.js)（Misskey対応）
- - - [Type-1 (インストール)
](https://wee.jp/userjs/1.user.js) （Misskey対応）
- - GitHub版(あまり更新されず古いです): 
- - - [Type-0 (インストール)](https://github.com/weepjp/InstanceTicker/raw/master/InstanceTicker.user.js)
- - - [Type-1 (インストール)
](https://github.com/weepjp/InstanceTicker/raw/master/InstanceTicker1.user.js)
- - - [DX (インストール)](https://github.com/weepjp/InstanceTicker/raw/master/InstanceTickerDX.user.js)（Misskey対応版 Type-1）
- の**いずれか1つを選び**、アクセスすると「ユーザースクリプトのインストール画面」になるはずなので、インストールボタン押下。
- **※ 表示違いの詳細は [DX](CSS_Matcha_DX) と [Type-0](Type0) と [Type-1](Type1) を、参照されたい。**

## もしも、お使いのインスタンスにユーザースクリプト反映されなかったら・・・
- 各自で [Tampermonkey](https://tampermonkey.net/) の編集画面で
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
- と、言う感じにお使いのインスタンスに合わせた設定が手動でできるのですが、面倒だったり #InstanceTicker 上で共有させたい場合は、鯖缶問わずに[表示エントリー](ENTRY)して下さい。

## 利点と欠点
- ブラウザの拡張ありきなので、互換性はマチマチかも知れません。
- - おそらくスマホブラウザ向けではない。
- - お使いの機種環境によってはうまくいかない場合もあります。

***

# 味の由来
- `@match` から、Matcha にした。
- それ以外、特に抹茶要素はない。

***

