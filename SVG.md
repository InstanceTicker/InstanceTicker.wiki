幻の機能。

# #InstanceTicker SVG

**#InstanceTicker SVG** とは、34.si にて、2023年05月22日に実装された実験機能。

SVG ファイルのティッカーを出力する機能である。

## 利用方法

> <u>svg.34.si/設置されてるドメイン</u> というURL

指定できるのは、設置されてるドメインであり、サーバー側が設定した表示用ドメインとは異なる。

<img src="https://svg.34.si/fedibird.com" width="240" height="16">

> https://svg.34.si/fedibird.com

例えば、social.vivaldi.net に設置されたサーバーでは、 表示用ドメインを vivaldi.net と設定している場合が存在するのだが、この場合は前者の指定が必須で、後者では参照できない。

<img src="https://svg.34.si/social.vivaldi.net" width="240" height="16">

> https://svg.34.si/social.vivaldi.net

また、国際化ドメイン名の場合は、 Punycode で指定する必要がある。

<img src="https://svg.34.si/mastodon.xn--t8jzbl7g.jp" width="240" height="16">

> https://svg.34.si/mastodon.xn--t8jzbl7g.jp

設置されてるドメインさえ分かれば、簡単に利用できるはずだが、スマホ向けではないほどメモリーとバッテリーを食うこと請け合い。

Fediverse に関わる用途であれば自由にお使いください。

## エラー時のメッセージ

<img src="https://camo.githubusercontent.com/cb0e0130d1974edac07e9ec6f0f3e247e9d873bff234454c569124f917fce22b/68747470733a2f2f33342e73692f7376672f736f636961" width="240" height="16">

- 存在しなかったか、参照できなかった場合は「NOTHING」。

***

<img src="https://camo.githubusercontent.com/35ef88ad3146428c39539a4189b3f141b47068a1ef8790c95c36e222170ff012/68747470733a2f2f33342e73692f7376672f6d7374646e2e6d69736f73692e7275" width="240" height="16">

- 非表示設定の場合は「HIDDEN」。

***

- 指定ドメイン無記入時や、mod ファイルに、直でアクセスした場合は、どんなメッセージかは、おたのしみ。

***


## 実装までの背景

2021年当時では、img src もしくは background-image で表示したSVGでは、アニメーションする画像を設置とか、Data URI 画像を設置とかすると、ブラウザによって正常に表示しないなど、動作が異なったことや、件数分ファイルを読み込むことから、経済的ではないとして採用を却下。

![image](https://github.com/InstanceTicker/InstanceTicker/assets/3696720/b16e8c1e-5e29-4266-be13-d196e0c623e7)

2021年の [2世代目](2ndGeneration) では、mod ファイルに、直でアクセスすると、SVG が表示されるのは、却下となった SVG 形式でのエラー表示である。

今現在では、主要のブラウザでは正常に表示されるようになったし、スマホブラウザでは何も表示されなかったはずのアニメーション画像は静止画だとは言え表示できる程度に進化してきてるので、構想から2年ごしの機能だったりするんだけど、件数分読み込むので、経済的ではないので、誰得。。。

## バージョンの変貌

* 2023/05/22 20:48 頃

* * svg.34.si/* に変更。以前のURLの場合は転送される。

* 2023/05/22 00:01 頃

* * 34.si/svg/* として公開。



