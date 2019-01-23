# 配信 CSS を読み込む玄人志向の「ゴマ味」

***

- **CSP (Content Security Policy) にひっかかると反映しませんので各自で解決下さい。**
- 以下のいずれかの方法があります。

## 「カスタムCSS」内に＜style＞～＜/style＞に入れる場合。
```css
@import url("https://wee.jp/css/InstanceTicker.css");
```

## ＜head＞～＜/head＞ に入れる場合。
```html
<link rel="stylesheet" media="all" href="https://wee.jp/css/InstanceTicker.css">
```

## 利点と欠点
- **CSP (Content Security Policy) にひっかかると反映しませんので各自で解決下さい。**（大事なことなので二回言います）
- スマホブラウザに対応します。
- リアルタイムで更新されますが、開発者が意図しない表示だったり表示されない危険もありますが、管理者はその責任は負いません。

***

# 味の由来
- [バニラ味](CSS_Vanilla)に対称的な色として、黒みのあるゴマ味とした。
- それ以外、特にゴマらしい要素はない。