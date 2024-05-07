# instances

**incetances** (instances.db) とは、#InstanceTicker のインスタンスリストをまとめたデーターベースファイルである。

[/InstanceTicker/InstanceTicker/instances 上にある。](https://github.com/InstanceTicker/InstanceTicker/tree/master/instances#readme)

旧名は「インスタンス・リスト」である。

ファイル形式は SQLite であり、編集は「Google Spreadsheet」で行い、書き出しは「DB Browser for SQLite」を愛用している。

SQLite にした理由は、ファイルを設置するだけで、データベースサーバーの設定不要で速攻で使える手軽さのためである。

# 概要

「[1代目](1ndGeneration)」は、TSV でまとめていたが、索引が容易である SQL を利用しようと思い立ったが、小規模な仕組みであることから SQLite に移行した。

SQLite に移行後のものを「[2代目](2ndGeneration)」としている。

かつては、リポジトリを別途にしていたが、2023/02/01 から #InstanceTicker 内に戻し、ディレクトリ別で分割している（ライセンス情報異なるため）。

# 仕様

テーブル「instance」内に、以下のカラムを格納している。

| id | sns | sc | wd | lang | host | domain | sname | text | width | tcolor | bcolor | scolor | bicon | sicon | iicon | entry | exity | webp | avif |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 連番号 | SNS<br>番号 | スケール（収容人数など） | ワイルドカード<br>ドメイン | メイン言語（サポートアカウント及び説明文の使用言語など） | ホスト名 | ドメイン名（リスト索引用） | ホスト名（v4.0.2用のスクリーンネーム用） | 表示名 | 画像の横幅 | 表示名色 | 背景色 | 表示名影色 | 画像領域の背景色 | 同一画像をIDで指定 | 画像情報（ライセンス）など | エントリー日時および開設日時 | 非表示日時 | webp（データURIスキーマ） | avif（データURIスキーマ） |
| ID Num | Social Media Num | Scale Score | Wildcard<br>Domain | Main Language | Host Name | Domain Name | Host Screen Name<br>(For v4.0.2) | Screen Text | Icon Width | Text Color | Back Color | Text Shadow Color | Icon Back Color | Same Icon of ID Num | Icon Information<br>(Image Licence) | Entry Day | Exit Day | webp<br>(Data URI Schema) | avif<br>(Data URI Schema) |


# 関連項目

* [2代目](2ndGeneration)
* [base62](base62)





