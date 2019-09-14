# ユーザースクリプト（user.js）な「抹茶ミックス味」
- [抹茶味](CSS_Matcha)からの抹茶ミックス味。
***
# 概要
- 元々は GitHub で配信されていたユーザースクリプトですが、だんだんコミットするのがだるくなってしまい、開発者的に管理が容易であるPHP仕様に移行することにしました。
- - ※ここで言う「PHP仕様」とは、PHPがユーザースクリプトを出力させる意味を表しています。

## 導入手順
- [Tampermonkey](https://tampermonkey.net/) 推奨です。
- - Chrome, Chromium, Vivaldi: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- - Firefox: [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- - Safari: [Tampermonkey](http://tampermonkey.net/?browser=safari)
- - Microsoft Edge: [Tampermonkey](https://www.microsoft.com/store/p/tampermonkey/9nblggh5162s)
- - Opera: [Tampermonkey](https://addons.opera.com/extensions/details/tampermonkey-beta/)

- ブラウザの拡張機能(アドオン)に 
[Tampermonkey](https://tampermonkey.net/) を、入れることができたら・・・
- - [Type-0 (インストール)](https://wee.jp/userjs/0.user.js)（Misskey対応）
- - [Type-1 (インストール)](https://wee.jp/userjs/1.user.js)（Misskey対応）
- [アニメーション無効](Typex)の場合は
- - [Type-0x (インストール)](https://wee.jp/userjs/0x.user.js)（Misskey対応）
- - [Type-1x (インストール)](https://wee.jp/userjs/1x.user.js)（Misskey対応）

- 現在 Pleroma での対応は、見送っています。

- の**いずれか1つを選び**、アクセスすると「ユーザースクリプトのインストール画面」になるはずなので、インストールボタン押下。
- **※ 表示違いの詳細は [Type-0](Type0) と [Type-1](Type1) と [Type-x](Typex) を、参照されたい。**

## もしも、お使いのインスタンスにユーザースクリプト反映されなかったら・・・
- 各自で [Tampermonkey](https://tampermonkey.net/) のダッシュボードから
```javascript
// @match        https://example.com/*
```
- とか
```javascript
// @match        https://mstdn.example.com/*
```
- とか
```javascript
// @match        https://*.example.com/*
```
- と、言う感じにお使いのインスタンスに合わせた設定が手動でできるのですが、面倒だったり #InstanceTicker 上で共有させたい場合は、鯖缶様本人であるかを問わず、お気軽に[表示エントリー](ENTRY)して下さい。

## 利点と欠点
- ブラウザの拡張ありきなので、互換性はマチマチかも知れません。お使いの機種環境ではうまく表示しない場合もあります。
- スマホブラウザ非推奨です。というか表示させる解決法募集中。。。
- - Android アプリ [「Dolphin Browser」向け Tampermonkey](https://www.tampermonkey.net/) では、おそらくCSP的な理由でうまく反映しませんでした。
- - iOS アプリ [Ohajiki](http://ohajiki.ios-web.com/) では、おそらくCSP的な理由でうまく反映しませんでした。
- スマホブラウザ用途を想定する場合は、[ゴマ味](CSS_Goma) [バニラ味](CSS_Vanilla) [ティラミス味](CSS_Tiramisu) のいずれかの導入が必須ということです。
- サーバーによっての独自設定やデザインの仕様によって、うまく表示しない場合もあります。鯖缶様に使えるように交渉してみて下さい。
- - 鯖缶様がそれに応じない場合は、残念ですがその独自設定を尊重し諦めて下さい。

***

# 味の由来
- `@match` から、[抹茶味](CSS_Matcha)が名付けられた（諸般の都合で廃止）。 
- さらに、[バニラ味](CSS_Vanilla)のPHPをいじったものを使用しているため、バニラ＋抹茶で、抹茶ミックス味とした。
- それ以外、特に抹茶やバニラ要素はない。
- 最後に余談。「抹茶ミックス」は weep が個人的に最も好きなソフトクリームの味です。

***

