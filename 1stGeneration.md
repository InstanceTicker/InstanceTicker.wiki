# #InstanceTicker (1世代目) 更新履歴
- 最初の名前は「インスタンススステッカー」だった。
- 当記事は「1世代目」当時の更新履歴であり、現在の状況とは異なる事情となっておりますので、ご了承下さい。
- - 当時は、 SubwayTooter と TheDesk に対応していた時代でした（現在は異なります）。。。

![image](https://user-images.githubusercontent.com/3696720/167214130-5101e3d2-4b5e-49e6-8185-f545d076a39a.png)

# Menu
- [Typeリスト表](#Typeリスト表)
- [更新履歴](#更新履歴)
  * [2018年](#2018年)
  * [2019年](#2019年)
  * [2020年](#2020年)
  * [2021年](#2021年)

# Typeリスト表
- Type は「好きなタイプを選べばいい」という謎の言葉が由来。
![image](https://user-images.githubusercontent.com/3696720/167690837-0806794e-e321-4eb7-8a3c-a7d15ab06364.png)


# 更新履歴

## 2018年

![image](https://user-images.githubusercontent.com/3696720/167607360-d72c9b08-94b7-46cd-a95b-7838e5ae5bce.png) ![image](https://user-images.githubusercontent.com/3696720/167599926-3d7a5ad4-a1f6-4560-8820-7336cb1fabb0.png)

- 2018年09月27日 - [小田急don](https://odakyu.app/) のカスタムCSSを見た weepjp が、それを参考に改造していったことが発端となっている。

![image](https://user-images.githubusercontent.com/3696720/167705995-657be2c9-310c-4b32-b90a-bb1371fe15e5.png)

- 2018年10月02日 - 作業フォルダには「インスタンススステッカー」と仮称をつけていた。実験に使用したサーバーは Cloudinary だった。
- 2018年10月05日 - #InstanceTickerに名称変更。「ステッカー」だと座りが悪いということで、響きが近い「ティッカー」とされた。

![image](https://user-images.githubusercontent.com/3696720/167214867-e1059b30-e980-48fb-bbd7-2c9d8ff8039e.png)

- 2018年10月06日 - [小田急don](https://odakyu.app/)管理者との協議の末、雑な配布は避け、Firebase Hosting でCSSを設置し「インスタンス管理者向け」という形で配信開始。その際のライセンスはクリエイティブ・コモンズだった。

![image](https://user-images.githubusercontent.com/3696720/167605573-bb7af1e8-9d03-44a6-8907-f3f944ec23bc.png) ![image](https://user-images.githubusercontent.com/3696720/167595152-236f63c8-1534-4ba9-8c3e-d9ff47b9c1a9.png)

- 2018年10月18日 - 使用サーバーを、Firebase Hosting から スターサーバーとさくらサーバーのウェブアクセラレータへ変更。
- 2018年10月21日 - ブラウザ拡張機能（ユーザースクリプト）にも用途拡大。
- 2018年10月25日 - greasyfork で、ブラウザ拡張機能用スクリプトを公開。
- 2018年11月05日 - Mastodon 2.6.x以降における「Content-Security-Policy」導入につき、外部鯖のCSS読み込みに難儀の意見が殺到したため、コピペ用の発行ページを開放。開発者のweepは、自身のお一人様インスタンスではこの発行ページを個人的に利用していた。
- 2018年11月08日 - [小田急don](https://odakyu.app/)との協議により、GitHub でリポジトリ公開するとともに、「MITライセンス」に変更。

![image](https://user-images.githubusercontent.com/3696720/167213267-9199d6e2-f1a8-4ee0-84b2-5c3d1184f167.png) 

- 2018年11月27日 - インスタンスリスト数が500箇所以上に。

![image](https://user-images.githubusercontent.com/3696720/167625215-b14275c7-7ec0-4415-9fa7-19a90b949dd3.png) 
![image](https://user-images.githubusercontent.com/3696720/167624856-252a65cf-7196-445d-a51e-cc08c395b57d.png)

- 2018年12月09日 - 鯖缶工場 の Discord でのやり取りがきっかけで、閲覧アプリでの搭載の実現化に向け、API （ただの tsv (タブ文字区切り)方式のテキストファイル。）を急遽用意し、Android用クライアントの Subway Tooter さらには、デスクトップ用クライアントの TheDesk の表示機能として搭載された。


## 2019年


![image](https://user-images.githubusercontent.com/3696720/219901433-a01a93aa-5ab2-4760-a56d-e5a4abcd0bb2.png)


- 2019年01月09日 - 連合タイムライン上で「インスタンス・ステッカー」というグッズ展開が注目されてたため、便乗して InstanceTickerSticker 発売を模索する(翌日の件で模索はたち消えとなる)。
- 2019年01月10日 - ライセンス問題および、管理者独断設定により第三者の権利や管理が自由ではない問題があるため、やり方を変える必要がある等の指摘がされ、問題解決に向けて方針を変えることに主力を向ける。

![image](https://user-images.githubusercontent.com/3696720/167699606-e7e3a555-e28c-44b6-937f-3b21eb299665.png)

- 2019年01月11日 - ライセンス問題を避けるために、まずは無難な代替アイコンの作成を始める。
- 2019年01月12日 - 妥協案として、Favicon を表示させることを思いつくが、負荷対策を考慮するためにキャッシュ機能の開発を始める。
- 2019年01月15日 - 表示名・アイコン・色設定をクリアし、代替アイコンに差し替え。

![image](https://user-images.githubusercontent.com/3696720/167215450-ec08d35f-1b19-4c5a-acc9-bace043bd8b6.png)

- 2019年01月21日 - **Type-0(代替アイコン表示) / Type-1(Favicon表示)** 仕様「表示 Type」を決定する。「Type」の由来は「それぞれ好きなタイプを選べばいい」から。
- 2019年01月24日 - Favicon キャッシュ機能が正常に動くようになり公開し、PHP構成もいろいろと複雑化したことと、状況をまとめるために、「[InstanceTicker Wiki](https://github.com/InstanceTicker/InstanceTicker/wiki)」(GitHub Wiki上) を開設し、解説ページをすべてそこに移転。
- 2019年02月02日 - Misskey 用のCSSを作成。
- 2019年02月03日 - Pleroma 用のCSSを仮作成（複数の問題があるため仮）。
- 2019年02月09日 - Pleroma 用のCSSの対応を断念し廃止。
- 2019年02月17日 - 関連商品ステッカー発売（のちに発売中止）。

![image](https://res.cloudinary.com/weep/it/mqee_bata_1_0_.gif)

- 2019年02月28日 - 文字数の多いインスタンス名では見切れる問題があるため、その対策として、文字が流れるアニメーションを模索。
- 2019年03月01日 - 文字が流れるアニメーションを導入。
- 2019年09月28日 - 利便性のためにやむを得ず、代替アイコンを各SNSが制定するロゴに変更。素材は取得した Favicon のものを使用している。
- 2019年10月04日 - モバイルユーザーからの不評につき文字が流れるアニメーションを廃止。
- 2019年11月23日 - [Kurage.cc](https://kurage.cc/) の管理人からのアイディアと要望による通知表示(プラス通知)を導入。
- 2019年12月06日 - Misskey と Dolphin の兼用CSSとして対応。
- 2019年12月31日 - Misskey と Dolphin CSS対応を断念し廃止。Mastodon を注力にする。


## 2020年

![image](https://res.cloudinary.com/weep/it/miyon_g1.gif)

- 2020年01月03日 - 著者名を看板娘の MiyonMiyon とし、weep は committer となる。 Cloudinary アカウントを取って（cloud name: miy ）すべての画像をそこに設置。
- 2020年01月10日 - Cloudinary の 機能を使って アイコンに白枠をつけた Type-2/Type-12 を試験的に追加。
- 2020年01月12日 - #InstanceTicker のすべての画像を Cloudinary 上に切替完了。　Mastodon 公式アカウントを開設する。
- 2020年01月13日 - GitHub Wiki での更新をとりやめ、「マストドン日本語ウィキ」（閉鎖済み）にて、更新履歴を移動させる。 Type-2/Type-12 を正式に追加。。
- 2020年01月15日 - ユーザースクリプト の ライセンスを GPL v3 に変更。
- 2020年01月末日 - 日本国外インスタンス大手の [QOTO](https://qoto.org/about/) や [koyu.space](https://koyu.space/about/) にて #InstanceTicker が導入された。QOTO が、Favicon がアニメーションしているため、#InstanceTicker では、初アニメーションアイコン設定となった。
- 2020年02月10日 - 通知表示(プラス通知)をデフォルトに設定し、Type-0/Type-1/Type-2 と Type-10/Type-11/Type-12 の差別化はなくなった。
- 2020年04月01日 - 初のエイプリルフールバージョンを試みる（全てのインスタンスが閉鎖状態の表示になる）。不評につき20時前後で元に戻すこととなった。
- 2020年06月01日 - CSS配信ドメインを「miy.pw」に変更。。
- 2020年07月12日 - 昨年末に廃止した Misskey 対応版を Type-40/Type-41/Type-42 で復活。Type-10/Type-11/Type-12 が Mastodon のみを表示する軽量版(Lite)として改められる。
- 2020年07月16日 - CSS変数を採用し、1.4MB 超えから 1MB未満の容量削減に成功。
- 2020年07月18日 - 「wee.jp」がアクセスできない状態となり、予定より早く23日頃から 410 を返すこととなった。
- 2020年07月18日 - 画像URLを miy.pw 上に変更。
- 2020年07月28日 - TheDesk の作者 Cutls P 氏が、#InstanceTicker の 代替となる「OpenSticker」を公開したことに伴い、TheDesk および SubwayTooter は「OpenSticker」仕様に移行された模様。
- 2020年07月30日 - Misskey フォークの「めいすきー」 が「インスタンス情報」として #InstanceTicker の代替機能が搭載された。
- 2020年07月31日 - 「OpenSticker」が公開したことに伴い API を 2020年10月06日に廃止することを告知。Type 個別にバージョン表示用イラストが設定される。
- 2020年09月01日 - 「miyon.net」鯖の不調によってたびたび投稿できなくなる致命的な現象に陥り、Mastodon「miyon.miyon.org」を開設し公式アカウントを移転。
- 2020年09月21日 - 「Prismo」「Plume」「Dolphin」「PSH」「gup.pe」をリストから除外（「Prismo」「Plume」「Dolphin」はのちにリストに再浮上）。
- 2020年10月06日 - 2周年。API を廃止（多忙であったため、廃止の完了は11日なった）。これにより、CSS のみの提供となる。
- 2020年10月11日 - セキュリティソフト(ESET)および、ブラウザのブラックリストに掲載されたドメインについては、非表示とする判断を下した。
- 2020年10月16日 - 画像を WebP 形式にする課題を打ち出した。
- 2020年10月20日 - Favicon.ico が適切に設定されていないかデッドリンクであるインスタンスは、原則非表示にする判断を下した。
- 2021年11月09日 - 公式アカウント（ [@InstanceTicker](https://miyon.miyon.org/@InstanceTicker/105180104590534550) ）の開設。
- 2020年11月27日 - 本家 Misskey が、めいすきー同様に「インスタンス情報」として #InstanceTicker の代替機能が搭載された（なお仕様は異なっている）。
- 2020年11月01日 - 上記に際して Misskey 対応版 (Type-40/Type-41/Type-42) を再び廃止。さらに軽量版(Type-10/Type-11/Type-12)の廃止。画像を全て WebP 形式に変更。
- 2020年12月05日 - GNU Social の表示をとりやめた。


## 2021年
- 2021年01月19日 - Misskey デフォルトアイコンの変更 (本家が変更されたことによるもの)。
- 2021年02月06日 - 敢えて区別していた Soapbox の分類を Pleroma に統合（Soapbox は Pleroma のフロントエンドであるため）。
- 2021年03月08日 - #MiyonTicker 開発に注力するため、この日のバージョン「202103081637」をもって更新が凍結されている。
- 2021年08月31日 - (実際は 30日の 23:55 頃) 開発した #MiyonTicker を #InstanceTicker に上書きさせ稼働。以後は [履歴](History) を参照。
