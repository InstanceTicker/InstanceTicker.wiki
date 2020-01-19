# #InstanceTicker_userjs
***
# 概要
- Greasy Fork → GitHub 設置版（[抹茶味](CSS_Matcha)）から、wee.jp 設置版（[抹茶ミックス味](CSS_Matcha_Mix)）を経て、リポジトリ分割を機に再び [抹茶味](CSS_Matcha) 形式に戻した上でライセンスを GPL-3.0 に変更。
- - 利用者にフォーク＆編集させることにする流れを想定。
- 内容に変化はなく従来のまま。
- 特に更新や修正することはない。

## 導入手順
- [Tampermonkey](https://tampermonkey.net/) 推奨。
- - Chrome, Chromium, Vivaldi: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- - Firefox: [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- - Safari: [Tampermonkey](http://tampermonkey.net/?browser=safari)
- - Microsoft Edge: [Tampermonkey](https://www.microsoft.com/store/p/tampermonkey/9nblggh5162s)
- - Opera: [Tampermonkey](https://addons.opera.com/extensions/details/tampermonkey-beta/)

- ブラウザの拡張機能(アドオン)に 
[Tampermonkey](https://tampermonkey.net/) を、入れることができたら・・・
- - [Type-0 (インストール)](https://github.com/MiyonMiyon/InstanceTicker_userjs/raw/master/0.user.js)
- - [Type-1 (インストール)](https://github.com/MiyonMiyon/InstanceTicker_userjs/raw/master/1.user.js)
- - [Type-2 (インストール)](https://github.com/MiyonMiyon/InstanceTicker_userjs/raw/master/2.user.js)
- - [Type-10 (インストール)](https://github.com/MiyonMiyon/InstanceTicker_userjs/raw/master/10.user.js)
- - [Type-11 (インストール)](https://github.com/MiyonMiyon/InstanceTicker_userjs/raw/master/11.user.js)
- - [Type-12 (インストール)](https://github.com/MiyonMiyon/InstanceTicker_userjs/raw/master/12.user.js)

- の **い ず れ か 1 つ を選び** 、アクセスすると「ユーザースクリプトのインストール画面」になるはずなので、インストールボタン押下。
- **※ 表示違いの詳細は [Type](Type) のリストを参照されたい。**

## フォークして対応サーバーを設定する方法
- 各自で [Tampermonkey](https://tampermonkey.net/) のダッシュボードから
```javascript
// @match  https://example.com/*
```
- とか
```javascript
// @match  https://mstdn.example.com/*
```
- とか
```javascript
// @match  https://*.example.com/*
```
- と、言う感じにお使いのインスタンスに合わせた設定して下さい。

## 利点と欠点
- ブラウザの拡張ありきなので、互換性はマチマチかも知れません。お使いの機種環境ではうまく表示しない場合もあります。
- スマホブラウザ非推奨です。というか表示させる解決法募集中。。。
- - Android アプリ [「Dolphin Browser」向け Tampermonkey](https://www.tampermonkey.net/) では、おそらくCSP的な理由でうまく反映しませんでした。
- - iOS アプリ [Ohajiki](http://ohajiki.ios-web.com/) では、おそらくCSP的な理由でうまく反映しませんでした。
- スマホブラウザ用途を想定する場合は、[ゴマ味](CSS_Goma) [バニラ味](CSS_Vanilla) [ティラミス味](CSS_Tiramisu) のいずれかの導入が必須ということです。
- サーバーによっての独自設定やデザインの仕様によって、うまく表示しない場合もあります（詳細後述）。
- わざわざユーザースクリプトを使わなくとも、テーマに採用しているサーバーを探すと良いでしょう。
- - [バニラ味](CSS_Vanilla) で採用されてる「[plustodon](https://plustodon.net/about)」や、 [ティラミス味](CSS_Tiramisu) で採用されてる「[ますとどんちほー](https://mstdn.kemono-friends.info/about)」 「[Fedibird](https://fedibird.com/about)」があります（実際にしてるかどうかは各自でご確認下さい）。

### 無保証事項
- **一部の鯖缶さん側からこの手のユーザースクリプトの利用阻止を施してるインスタンスさんを確認しています。**
- - そのため絶対に利用できるという保証はありません。バニラ(未改造)状態の Mastodon を推奨しております。
- - 鯖缶さん側が阻止することも自由ですので、利用者さんは諦めて使えるところを探して下さい。
- - 阻止方法はその鯖缶さんにソースコードや運用方法を開示してもらったりして下さい。#InstanceTicker の管理者は関知しません。

***

# 由来
- そのまんま。

***

