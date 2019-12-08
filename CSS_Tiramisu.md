# サイトテーマで導入（ティラミス味）。
- 最近、この方法での導入鯖増えてます！

***
- 2019年12月31日 Misskey,Dolphin 対応終了します。
- Mastodon に対応しています。Pleroma ほかは、対応予定ありません。

***

![ますとどんちほーでの導入画像](https://res.cloudinary.com/weep/image/upload/v1549698744/img/sitetheme.png)
- 画像は、[ますとどんちほー](https://mstdn.kemono-friends.info/) のユーザー設定「サイトテーマ」より。

***
- この方法は、利用者側が「ユーザー設定」から「サイトテーマ」で選択する形になるので、オンオフは各ユーザーの自由になるので、より柔軟な方法だと言えます。
- - [CSS読み込み](CSS_Goma) と [ユーザースクリプト](CSS_Matcha) の 良いとこ取りのようなもの。
- **この方法は、CSP (Content Security Policy) にひっかかるとCSSがエラーで反映しませんので、対処法がわからない人はご注意下さい。**
- **この方法は、Mastodon のライセンス的には、改造したらフォークしてGitHubに差分をコミットして公開する必要があります。**
***

## 導入についての注意
- 導入は自己責任でお願いします。
- こちらではサポートできませんので、実際に導入された皆さんに聞いてみて下さい（他力本願）。

***

### 導入事例 (GitHub の commit 例を見て習って下さい)

- [Add Theme "InstanceTicker" · maa123/mastodon@74d014c](https://github.com/maa123/mastodon/commit/74d014ca645389db770547f811838e57630790db)
- - [ますとどんちほー](https://mstdn.kemono-friends.info/) での 導入例。
- - - もしかして、[最速](https://library.kemono-friends.info/%E3%82%B5%E3%82%A4%E3%83%88%E3%83%86%E3%83%BC%E3%83%9E)導入者？

***

- [Add instance-ticker theme · noellabo/mastodon@f6cc06a](https://github.com/noellabo/mastodon/commit/f6cc06a0b6dd391732ef5b0d58ac2bf7f8f69c2e)
- - [dtp-mstdn.jp](https://dtp-mstdn.jp/) での 導入例 **(master / v2.7.2 or v2.8以降)**。
- - - こちらでは、[Type-0](Type0) と [Type-1](Type1) の両者を導入する手順です。
- - - CSP の対処する方法も含まれてます。

***

# 味の由来
- 豪華な味にしたかったので、ティラミス。
- テーマの響きで思い出すアイスの味はティラミス味くらいかなと。