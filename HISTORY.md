# 更新履歴
- 宇宙からのコーシン
***
## 2018年デザイン
- [2018年デザイン](HISTORY2018)

***
## 2019年デザイン
- [2019年デザイン](HISTORY2019)

***
## 2020年デザイン
### **2020年01月03日**
- リポジトリを4つに分割することになった（リポジトリ1つで管理していたためライセンス統一状態になっていた）。
- - [#InstanceTicker](https://github.com/MiyonMiyon/InstanceTicker) - [CSS](CSS), [当Wiki](https://github.com/MiyonMiyon/InstanceTicker/wiki/)
- - [#InstanceTicker_list](https://github.com/MiyonMiyon/InstanceTicker_list) - [リスト(TSV)](LIST)
- - [#InstanceTicker_design](https://github.com/MiyonMiyon/InstanceTicker_design) - デザイン
- - [#InstanceTicker_userjs](https://github.com/MiyonMiyon/InstanceTicker_userjs) - [ユーザースクリプト](CSS_Matcha_Mix)
- - Type-2/Type-12 の仕様書を書く。
- - CSS で、画像に白のアウトラインをつける術がなく(仮につけたら文字と背景色すべてに反映される)、画像そのものにつける手しかなく、それがURL制御でできるのが [Cloudinary](Cloudinary) だったため、それなら画像をすべて [Cloudinary](Cloudinary) に格納しとこうとなった。
- - #InstanceTicker 専用の [Cloudinary](Cloudinary) アカウントを取って（cloud name: `miy` ）すべての画像の大きさを調整し、実験した結果は素直にうまくいった。

### **2020年01月10日**
- [Type-2/Type-12](Type2) を試験的に追加。

### **2020年01月12日**
- #InstanceTicker のすべての画像を [Cloudinary](Cloudinary) 上に切り替えを完了。

### **2020年01月13日**
- [Type-2/Type-12](Type2) を正式に追加。
- リポジトリ分割に伴い、サイト上のライセンス表記の変更作業を行う。
- [userjs](CSS_Matcha_Mix) の更新 Type-2 対応させるついでに、プラス通知にようやく対応。

