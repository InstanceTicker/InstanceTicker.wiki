# 配信 CSS を読み込む玄人志向の「ゴマ味」
- ゴマーゴマーごまんぞくー。ゴマがいっぱいごまんぞくー。
***
- 2019年12月31日 Misskey,Dolphin 対応終了します。
- Mastodon に対応しています。Pleroma ほかは、対応予定ありません。

***
- **CSP (Content Security Policy) にひっかかると反映しませんので各自で解決下さい。**
- 以下のいずれかの方法があります。

## 「カスタムCSS」内に＜style＞～＜/style＞に入れる場合。
### [Type-0](Type0)
```css
@import url("https://wee.jp/css/0.css");
```
### [Type-1](Type1)
```css
@import url("https://wee.jp/css/1.css");
```


## ＜head＞～＜/head＞ に入れる場合。
### [Type-0](Type0)
```html
<link rel="stylesheet" media="all" href="https://wee.jp/css/0.css">
```
### [Type-1](Type1)
```html
<link rel="stylesheet" media="all" href="https://wee.jp/css/1.css">
```

## 利点と欠点
- **CSP (Content Security Policy) にひっかかると反映しませんので各自で解決下さい。**（大事なことなので二回言います）
- スマホブラウザに対応します。
- リアルタイムで更新されますが、開発者が意図しないミスをやらかす場合があり、管理者はその責任は負いません。

## CSS の ライセンス
[MIT License](LICENSE#instanceticker-css-tsv-and-userjs) です。
```text
Copyright ©2018-2019 weepjp https://github.com/weepjp
ORIGINAL CSS Copyright ©2018 kyori19 https://github.com/kyori19
Released under the MIT license https://opensource.org/licenses/MIT
```

***

# 味の由来
- [バニラ味](CSS_Vanilla)に対称的な色として、黒みのあるゴマ味とした。
- それ以外、特にゴマらしい要素はない。