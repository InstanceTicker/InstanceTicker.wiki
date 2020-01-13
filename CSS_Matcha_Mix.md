# ユーザースクリプト（user.js）な「抹茶ミックス味」
- [抹茶味](CSS_Matcha)からの抹茶ミックス味。
***
# 概要
- Mastodon 上での表示に対応する user.js です。
- 2019年12月31日 Misskey,Dolphin 対応終了します。
- Pleroma ほかは、対応予定ありません。

## 導入手順
- [Tampermonkey](https://tampermonkey.net/) 推奨です。
- - Chrome, Chromium, Vivaldi: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- - Firefox: [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- - Safari: [Tampermonkey](http://tampermonkey.net/?browser=safari)
- - Microsoft Edge: [Tampermonkey](https://www.microsoft.com/store/p/tampermonkey/9nblggh5162s)
- - Opera: [Tampermonkey](https://addons.opera.com/extensions/details/tampermonkey-beta/)

- ブラウザの拡張機能(アドオン)に 
[Tampermonkey](https://tampermonkey.net/) を、入れることができたら・・・
- - [Type-0 (インストール)](https://wee.jp/userjs/0.user.js)
- - [Type-1 (インストール)](https://wee.jp/userjs/1.user.js)
- - [Type-2 (インストール)](https://wee.jp/userjs/2.user.js)

- の **い ず れ か 1 つ を選び** 、アクセスすると「ユーザースクリプトのインストール画面」になるはずなので、インストールボタン押下。
- **※ 表示違いの詳細は [Type](Type) のリストを参照されたい。**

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
- サーバーによっての独自設定やデザインの仕様によって、うまく表示しない場合もあります（詳細後述）。
- わざわざユーザースクリプトを使わなくとも、テーマに採用しているサーバーを探すと良いでしょう。
- - [バニラ味](CSS_Vanilla) で採用されてる「[plustodon](https://plustodon.net/about)」や、 [ティラミス味](CSS_Tiramisu) で採用されてる「[ますとどんちほー](https://mstdn.kemono-friends.info/about)」 「[Fedibird](https://fedibird.com/about)」があります（実際にしてるかどうかは各自でご確認下さい）。

### 無保証事項
- **一部の鯖缶さん側からこの手のユーザースクリプトの利用阻止を施してるインスタンスさんを少なからず確認しています。**
- - そのため絶対に利用できるという保証はありません。バニラ(未改造)状態の Mastodon を推奨しております。
- - 鯖缶さん側が阻止することも自由ですので、利用者さんは諦めてよそで使えるところを探して下さい。
- - 阻止方法はその鯖缶さんにソースコードや運用方法を開示してもらったりして下さい。#InstanceTicker の管理者は関知しません。

***

# 味の由来
- `@match` から、[抹茶味](CSS_Matcha)が名付けられた（諸般の都合で廃止）。 
- さらに、[バニラ味](CSS_Vanilla)のPHPをいじったものを使用しているため、バニラ＋抹茶で、抹茶ミックス味とした。
- それ以外、特に抹茶やバニラ要素はない。
- 最後に余談。「抹茶ミックス」は weep が個人的に最も好きなソフトクリームの味です。

***

