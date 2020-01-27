# InstanceTicker_List (タブクリア味)
- 飲んで頂ければわかります。

***

## 概要
- Webサービスやアプリサービスの開発者様向けに「[インスタンス・リスト情報](https://wee.jp/instance/)」を、API で配信しています。
- TSV (タブ区切りのデータ配列) を配信しています。
- この API 配信のきっかけは「[Subway Tooter](https://play.google.com/store/apps/details?id=jp.juggler.subwaytooter&hl=ja)」と「[TheDesk](https://thedesk.top/)」での機能導入に向けての話し合いによって、公開したものです。
- API 使用についてのご質問・ご相談は、その話し合いの場になった「[鯖缶工場内の #InstanceTicker テキストチャット](https://discord.gg/tCgghdP)」(Discord)にて行われておりますので、チェックして下さい。
- 「URLどこ？」って開発者様は、[お問い合わせ](Contact_Me)下さい。

## CSV (カンマ区切りのデータ配列) での配信は？
- 配信の予定はありません。

## json での配信は？
- (今のところは)配信の予定はありません。
- TSVで我慢して下さい。

## データのオフセット。
### [0] SNSの種類(FSNS)
- - [0][0]にはバージョンとライセンスが載ります。
- 0 - ![アイコン](https://res.cloudinary.com/miy/i/0.png) - [GNU Social](https://gnu.io/social/)
- 1 - ![アイコン](https://res.cloudinary.com/miy/i/1.png) - [Mastodon](https://joinmastodon.org/) For Japan
- 2 - ![アイコン](https://res.cloudinary.com/miy/i/2.png) - [Mastodon](https://joinmastodon.org/) For Global
- 3 - ![アイコン](https://res.cloudinary.com/miy/i/3.png) - [Pleroma](https://pleroma.social/)
- 4 - ![アイコン](https://res.cloudinary.com/miy/i/4.png) - [Misskey](https://joinmisskey.github.io/ja/)
- 5 - ![アイコン](https://res.cloudinary.com/miy/i/5.png) - [PeerTube](https://joinpeertube.org/)
- 6 - ![アイコン](https://res.cloudinary.com/miy/i/6.png) - [Juick](https://juick.com/)
- 7 - ![アイコン](https://res.cloudinary.com/miy/i/7.png) - [Write Freely](https://writefreely.org/)
- 8 - ![アイコン](https://res.cloudinary.com/miy/i/8.png) - [Pixelfed](https://pixelfed.org/)
- 9 - ![アイコン](https://res.cloudinary.com/miy/i/9.png) - [NextCloud](https://nextcloud.com/)
- 10 - ![アイコン](https://res.cloudinary.com/miy/i/10.png) - [Hubzilla](https://project.hubzilla.org/page/hubzilla/hubzilla-project)
- 11 - ![アイコン](https://res.cloudinary.com/miy/i/11.png) - [Osada](https://zotlabs.com/osada/)
- 12 - ![アイコン](https://res.cloudinary.com/miy/i/12.png) - [friendi.ca](https://friendi.ca/)
- 13 - ![アイコン](https://res.cloudinary.com/miy/i/13.png) - [diaspora*](https://diasporafoundation.org/)
- 14 - ![アイコン](https://res.cloudinary.com/miy/i/14.png) - [WordPress ActivityPub](https://ja.wordpress.org/plugins/activitypub/)
- 15 - ![アイコン](https://res.cloudinary.com/miy/i/15.png) - [prismo](https://prismo.xyz/)
- 16 - ![アイコン](https://res.cloudinary.com/miy/i/16.png) - [Plume](https://joinplu.me/)
- 17 - ![アイコン](https://res.cloudinary.com/miy/i/17.png) - [Gab Social](https://gab.com/)
- 18 - ![アイコン](https://res.cloudinary.com/miy/i/18.png) - [Dolphin](https://github.com/syuilo/dolphin)
- 19 - ![アイコン](https://res.cloudinary.com/miy/i/19.png) - [Socialhome](https://socialhome.network/)
- 20 - ![アイコン](https://res.cloudinary.com/miy/i/20.png) - [gup.pe](https://gup.pe/)
- 21 - ![アイコン](https://res.cloudinary.com/miy/i/21.png) - PSH
- 22 - ![アイコン](https://res.cloudinary.com/miy/i/22.png) - [Soapbox](https://gitlab.com/soapbox-pub/soapbox)

### [1] 表示名(TXT)
- ティッカーに表示される名称です。
- またはサブドメインが省略されたドメインの場合があります。

### [2] ドメイン(DMN)
- 判定するドメインです。

### [3] 独自文字色(TXC)
- 名称の文字色です。

### [4] 独自背景色(BGC)
- グラデーションする背景色です。
- カンマで区切って色数を増やすことで虹色も再現できます。
- グラデーションを無効にする機能はありません。

### [5] 画像パス(IMP)
- アイコン画像先です。
- - [Cloudinary](Cloudinary) を使っています。

### [6] 画像横幅(IMW)
- 画像横幅のピクセル数値で、名称表示字の画像分の余白です。
- 名称を表示せず画像表示の場合は 0 となります。

### [7] 画像情報(IMI)
- 画像の著作権情報などです。
- 画像使用は原則として許諾を取りませんが、著作権者公示しています。

### [8] Wiki 記事URL等(URL)
- 該当インスタンスの解説ページです。
- ほぼ、マストドン日本語ウィキの記事をてきとーに貼ってます。

### [9] <s>認定証</s> → 固定番号(ID)
- <s>該当インスタンスに #InstanceTicker を導入していることを weep が確認した時の証で、その導入した証拠のトゥートURL等を入れます。</s>（2019/07 頃 廃止というか自然消滅）
- 固定番号。こちらが勝手に割り振ってます（2019/09/20 から導入）。
- - <s>※ 閉鎖済みを経て抹消された固定番号は新規加入鯖に使いまわすこともあります。</s>復活した場合を除き、使い回すことはやめました。
- 狙って番号をつけることがありますが、これはたまたまです。
- - 39 - social.mikutter.hachune.net
- - 765 - pl.765racing.com
- - 839 - mikumikudance.cloud

### [10] 画像著作権URL(IML)
- [7] では書ききれないことや、その出処のURL。

### [11] History(HIS)
- 履歴とかそういうの。

### [12] 表示名シャドウ色(TXS)
- 個別で表示名[1]のシャドウ色を設定するためのもの。
- 未設定（デフォルト）の場合は、背景色[4]（カンマ区切りの複数の場合は1番目の色）が使われる。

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

# リポジトリ

- [#InstanceTicker_list](https://github.com/MiyonMiyon/InstanceTicker_list)
