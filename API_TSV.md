# TSV (タブクリア味)
- 飲んで頂ければわかります。

***

## 概要
- Webサービスやアプリサービスの開発者様向けに「[インスタンス・リスト情報](https://wee.jp/instance/)」を、API で配信しています。
- TSV (タブ区切りのデータ配列) を配信しています。
- この API 配信のきっかけは「[Subway Tooter](https://play.google.com/store/apps/details?id=jp.juggler.subwaytooter&hl=ja)」と「[TheDesk](https://thedesk.top/)」での機能導入に向けての話し合いによって、公開したものです。
- API 使用についてのご質問・ご相談は、その話し合いの場になった「[鯖缶工場内の #InstanceTicker テキストチャット](https://discord.gg/tCgghdP)」(Discord)にて行われておりますので、チェックして下さい。
- 「URLどこ？」って開発者様は、とりあえず「[鯖缶工場内の #InstanceTicker テキストチャット](https://discord.gg/tCgghdP)」(Discord)までお問い合わせ下さい（URL分かってても声かけてください）。

## CSV (カンマ区切りのデータ配列) での配信は？
- 配信の予定はありません。

## json での配信は？
- 配信の予定はありません。
- TSVで我慢して下さい。

## データの説明。
### [0] SNSの種類オフセット
- 分散SNSの種類(ソフトウェア)を数値で分類しています。
- 予告なく、種類は追加されます。
- - 種類の数値一覧
- - - 0 == ![アイコン](https://wee.jp/2/0.png) - [GNU Social](https://gnu.io/social/)
- - - 1 == ![アイコン](https://wee.jp/2/1.png) - [Mastodon](https://joinmastodon.org/) (Japan)
- - - 2 == ![アイコン](https://wee.jp/2/2.png) - [Mastodon](https://joinmastodon.org/) (Global)
- - - 3 == ![アイコン](https://wee.jp/2/3.png) - [Pleroma](https://pleroma.social/)
- - - 4 == ![アイコン](https://wee.jp/2/4.png) - [Misskey](https://joinmisskey.github.io/ja/)
- - - 5 == ![アイコン](https://wee.jp/2/5.png) - [PeerTube](https://joinpeertube.org/)
- - - 6 == ![アイコン](https://wee.jp/2/6.png) - [Juick](https://juick.com/)
- - - 7 == ![アイコン](https://wee.jp/2/7.png) - [Write Freely](https://writefreely.org/)
- - - 8 == ![アイコン](https://wee.jp/2/8.png) - [Pixelfed](https://pixelfed.org/)
- - - 9 == ![アイコン](https://wee.jp/2/9.png) - [NextCloud](https://nextcloud.com/)
- - - 10 == ![アイコン](https://wee.jp/2/10.png) - [Hubzilla](https://project.hubzilla.org/page/hubzilla/hubzilla-project)
- - - 11 == ![アイコン](https://wee.jp/2/11.png) - [Osada](https://zotlabs.com/osada/)
- - - 12 == ![アイコン](https://wee.jp/2/12.png) - [friendi.ca](https://friendi.ca/)
- - - 13 == [WordPress](https://wordpress.org/plugins/activitypub/)
- - - 14 == 
- - - 15 == 
- - - 16 == 
- - - 17 == 
- - - 18 == 
- - - 19 == 
- - - 20 == 

### [1] インスタンス名（またはドメイン）
- ティッカーに表示される名称です。
- またはサブドメインが省略されたドメインの場合があります。

### [2] ドメイン
- 判定するドメインです。

### [3] 独自文字色
- 名称の文字色です。

### [4] 独自背景色
- グラデーションする背景色です。
- カンマで区切って色数を増やすことで虹色も再現できます。
- グラデーションを無効にする機能はありません。

### [5] 画像パス
- 画像URLです。

### [6] 画像横幅
- 画像横幅のピクセル数値で、名称表示字の画像分の余白です。
- 名称を表示せず画像表示の場合は 0 となります。

### [7] 画像情報
- 画像の著作権情報などです。
- 画像使用は原則として許諾を取りませんが、著作権者公示しています。

### [8] Wiki 記事URL等
- 該当インスタンスの解説ページです。
- ほぼ、マストドン日本語ウィキの記事をてきとーに貼ってます。

### [9] 認定証
- 該当インスタンスに #InstanceTicker を導入していることを weep が確認した時の証で、その導入した証拠のトゥートURL等を入れます。

### [10] 画像著作権URL
- [7] では書ききれないことや、その出処のURL。

### お尻のけつばん（尻だけに）
- 最後に「タブ」と「けつばん」を余計めに入れないとバグることが判明しています。
- 一見無駄なものですが、これも大事な下半身です。

***

## 備考
- 事前なく手動で更新されます。
- 適切でない用途での乱用が相次ぎ発覚したら、配信方法を変更する場合があります。
- タイプ[0] の部分が取得できない場合は、ばっさりとナシ(注釈的なもの)としたほうが無難です。
- キャッシュしたり、404 とかのエラーが出たら取得をやめるとかの対策を講じた方が超無難です。
- URL別で、[Type-0](Type0) および [Type-1](Type1) が配信されています。

***

# 味の由来
- 「タブ」から連想する味は「タブクリア」しか思いつかなかった。

***

# ライセンス

- このTSVデータは [MIT License が適用されます](LICENSE#instanceticker-css-tsv-and-userjs)。
