# #InstanceTicker (2世代目)
- 2世代目コードネームは「#MiyonTicker」です。

![image](https://user-images.githubusercontent.com/3696720/167214130-5101e3d2-4b5e-49e6-8185-f545d076a39a.png)


# Menu
- [Typeリスト表](#Typeリスト表)
- [更新履歴](#更新履歴)
  * [2020年](#2020年)
  * [2021年](#2021年)
  * [2022年](#2022年)

# Typeリスト表

![image](https://user-images.githubusercontent.com/3696720/167691209-66b3a595-52b7-4740-b8fc-4ac80392e49f.png)

# 更新履歴


## 2020年

- かねてより 1から作り直す意向があり、#Instance<u>s</u>ticker などの適当な仮名をつけて計画していたが、#MiyonTicker に至っている。
- 2020年12月24日 - 後継である #MiyonTicker の開発を発表。

## 2021年

![image](https://user-images.githubusercontent.com/3696720/167601804-82851d3a-ded4-4e71-ac53-605f9b27eca8.png)

- 2021年02月09日 - インスタンスリストのデータベース（SQLite）移植作業が行われた。エントリー日（entry）が未確定の場合はこの日付になっている。[現在の instances](instances) である。
- 2021年08月31日 - (実際は 30日の 23:55 頃) #InstanceTicker を #MiyonTicker の仕様に移行が完了。名称は #InstanceTicker のまま継続された。
- 2021年11月01日 - みよんみよん(別の中の人)が運営チームから卒業し、ただのマスコットキャラクターとなる。
- 2021年11月21日 - Lemmy および BookWyrm のインスタンスを追加。
- 2021年12月09日 - チームとしての MiyonMiyon は解散。ライセンス表記の MiyonMiyon から weepjp に戻った。
- 2021年12月31日 - 海外からの要望で CloudFlare 無しバージョンの「Ticker Blue」を開設（のちに閉鎖）。

## 2022年

![image](https://user-images.githubusercontent.com/3696720/167602716-ba3764b3-5955-4e6e-8115-b579093aff28.png)

- 2022年01月07日 - CSSの末尾に CSS 容量を記載（たまに数値がおかしくなるバグがある）。
- 2022年02月11日 - リストデータの TSV ファイルを GitHub で公開する。[現在の instances](instances)。
- 2022年02月20日 - 「Ticker Blue」の使用状況がゼロであることと、「miy.pw」との並列運営が困難であると判断し、両者ともCloudFlare 無しの「inst.ance.tk」を新設しドメイン移行を発表。
- 2022年02月25日 - 「itk.pw」ドメインを画像用ドメインに新設。
- 2022年03月04日 - 「inst.ance.tk」に完全移行完了。

![image](https://res.cloudinary.com/weep/it/miyon_3d.gif)

- 2022年03月12日 - [みよんみよん](MiyonMiyon)のデザインを3Dに一新。
- 2022年03月23日 - トップページをリニュアル。
- 2022年03月28日 - 開発者入院につき更新凍結を報告。
- 2022年04月26日 - 開発者退院につき更新再開を報告。
- 2022年04月29日 - Mastodon にて数年間タイムライン上に浮上が確認できなかった「Hubzilla」と「Juick」をリストから除外。[instances](instances)を別途で新設し、非公開であった画像データを公開することとした。画像データの著作権の事情でライセンスは制定していない。
- 2022年05月07日 - 「マストドン日本語ウィキ」において 2020年01月13日 から、「#InstanceTicker」の更新履歴やあらゆる解説の記述をその都度おこなってっていたが、そのサイトが閉鎖されたことに伴い、更新履歴を GitHub Wiki 上に復活させた（内容は「マストドン日本語ウィキ」の記述を参考に修正・加筆したものとなっている）。
- 2022年05月20日 - スタートボタンメニュー下部のバージョン表示に、みよんみよんを表示させるテスト。

![image](https://user-images.githubusercontent.com/3696720/173625910-b32a138b-780d-4158-8072-1c8971d1881a.png)

- 2022年06月04日 - スタートボタンメニュー下部のバージョン表示に、みよんみよんをランダム表示させ、アップデートが確認されると「UPDATE!」と表示される。
![image](https://user-images.githubusercontent.com/3696720/173625013-9b64a9f4-3191-4851-b643-bdea7869947d.png)
- 2022年06月08日 - [miy.pw](https://miy.pw/)を復帰。[Qoto.org](https://qoto.org/) がための措置。基本的に [inst.ance.tk](https://inst.ance.tk/) と同様だがCSS や ユーザースクリプトのURLは、[inst.ance.tk](https://inst.ance.tk/) に誘導するようになっている。
- 2022年11月17日 - Mastodon v4.0.2 に対応した [mod402](mod#mod402) を追加。
- 2022年12月05日 - 稼働ドメイン inst.ance.tk から 34.si に誘導開始。
- 2022年12月15日 - 旧ドメイン（wee.jp, miy.pw, itk.pw など）で、部分的に対応。
- 2022年12月24日 - ソース公開。

## 2023年
- 2023年02月01日 - 最新バージョン稼働サーバーを「34.si」に変更し、**inst.ance.tk, wee.jp, miy.pw, itk.pw, 34.wtf（以下、旧ドメイン）**は、安定版として重大な変更がない限りアップデートしない方針へ。
- 2023年02月08日 - 強制的にホスト名を表示オンオフ機能「fost」機能を追加。「fost」は、めいめい氏[命名](https://misskey.m544.net/notes/71862bf6c97029754b50301f)。URL末端に「?fost」を入れることでオンになる。
- 2023年02月09日 - [BirdsiteLive](https://github.com/NicolasConstant/BirdsiteLive) を 非表示にし、[Wildebeest](https://github.com/cloudflare/wildebeest)(CloudFlare 製 Mastodon 互換ソフトウェア) の分類開始。

![image](https://user-images.githubusercontent.com/3696720/232459720-2f4a7ab4-180c-44cb-87fe-2f83d93d7a89.png)

- 2023年02月14日 - [takahe](https://github.com/jointakahe/takahe) の分類開始。
- 2023年02月24日 - 旧ドメインにて、諸事情（一部画像変更によって整合性の都合があったため）で緊急アップデート。
- 2023年03月03日 - [mostr.pub](https://gitlab.com/soapbox-pub/mostr) (Nostr と ActivityPub の相互配信サーバー) の分類開始。
- 2023年03月14日 - [Mitra](https://codeberg.org/silverpill/mitra) の分類開始。
  - [notestock](https://notestock.osa-p.net/) をその他のソフトウェアとして分類開始。
- 2023年03月17日 - Mastodon のロゴの変更（旧バージョンは個別設定）。
- 2023年07月31日 - ソフトウェアの区分を細分化しフォークの区分も開始。更新から半年すぎたので旧ドメインをこの日に更新。
  - したがって、[Akkoma](https://akkoma.dev/) と [Firefish(calckey)](https://joinfirefish.org/ja/) と [FoundKey](https://akkoma.dev/FoundKeyGang/FoundKey) の分類開始となり、大幅な改修となる。
- 2023年08月01日 - 廃止していた Dolphin および birdsitelive(bird.makeup を含む)の分類が復活。
- 2023年08月06日 - Hostdon を契約し [#InstanceTicker 公式アカウント](https://ticker.hostdon.ne.jp/@instance) の再設立。
- 2023年08月09日 - 「Ebisskey」 と 「CherryPick および azpick」 の分類を開始。
- 2023年08月13日 - [Iceshrimp](https://iceshrimp.dev/iceshrimp/iceshrimp) の分類開始。
- 2023年08月17日 - [mod402](mod#mod402) にて、重大な不具合があったため修正。後日に旧ドメインも更新。
- 2023年08月30日 - miyon.miyon.org の閉鎖。
- 2023年09月03日 - 想定していたリスト上限 `3843` に迫っていた。リスト空き数が `996` と3桁に下回っていた。
- 2023年09月09日 - リスト上限を `7687` まで拡大。1部3文字分を使用となる（1 - 1ZZ）。
- 2023年09月23日 - [Concurrent](https://concurrent.world/welcome/) の分類開始。
- 2023年09月29日 - [Sharkey](https://joinsharkey.org/) の分類開始。
- 2023年10月01日 - **2024年10月06日に凍結予定**を発表。ここで言う「凍結」とはアップデートしないまま稼働することを意味します。
- 2023年10月02日 - 2024年10月06日凍結についての[記事を更新](https://weep.fanbox.cc/posts/6769173)。
- 2023年10月06日 - 5周年の夜のアップデートにて不備があり [mod402](mod#mod402) にて影響がでた。[mod330](mod#mod330) では問題はなかった。
- 2023年10月18日 - css と [mod330](mod#mod330) は同内容であるが、別々のファイルで更新していたが、1つのファイルに済むように修正。
- 2023年10月21日 - [mod402](mod#mod402) にて、別の重大な不具合があったため修正。後日に旧ドメインも更新。
- 2023年10月29日 - Mobilizon の分類開始。
- 2023年10月30日 - Mbin の分類開始。
- 2023年12月15日 - [Threads](https://www.threads.net) の分類開始。



## 2024年
- 2024年04月26日 - NeoDB の分類開始。
- 2024年04月28日 - 暫定的に Nexkey の分類を開始。
- 2024年05月06日 - 各種 [Brid.gy](https://brid.gy/) ドメインに対応。
- 2024年09月02日 - 独自Favicon表示の対応取りやめ。
- 2024年09月04日 - 画像を Data URI オンリーに。
- 2024年10月06日 - 更新凍結。
- 2024年10月25日 - Mastodon アップデートにより、 [mod402](mod#mod402) で対応しきれない事象があったため、急遽 [mod430](mod#mod430) を新設した。

![image](https://github.com/user-attachments/assets/9d32749a-8653-49ab-b56d-2978a148c0b3)


## 2025年
- 2025年03月05日 - リポジトリ上にPHPファイル等を削除し、CSSのみ設置。
- 2025年11月09日 - レンタルサーバー側のサーバー移転に対応できず放置したため、サイトが不調。
- 2025年11月18日 - 17日に事態に気づき対応し、18日に復旧。以後「jsDelivr」参照を推奨する。
- 2026年01月07日 - InstanceTicker のサイトのドメインを、inst.ance.tk から ticker.jp に変更。
