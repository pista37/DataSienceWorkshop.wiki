## このwikiについて
* 当wikiは書籍 "Data Smart" について、Data Science Workshop で扱った内容を備忘録として記録するものです。  
* 当wikiは現在public公開となっており、誰でもこのwikiを参照出来る状態にあります。**不特定多数に閲覧される可能性があることに注意してください。**  
* 予習・復習等で新たな理解が生じた場合は、積極的な書き込みをお願いします。  
* 個人的な所感や、正確性に不安がある記述などの場合は、書き込みの最後に名前の記入をお願いします。（ハンドルネームでも構いません）  
* wikiの編集には管理者の承認が必要です。参加者はGitHub登録後、共有ドライブの参加者管理シートにGitHubIDの記入をお願いします。

## 勉強会の概要  
* 予習は必須ではない。（できればして欲しい）  
* 基本は山田が概説。部分部分で討論をし、理解の補足をして欲しい。（コアメンバーも概要しか理解できていないので）  
* 勉強会を行いながら、wikiを更新していく。（予習・復習での更新も歓迎！！）  
* 基本、Excel。希望者がいればRも。  
* 二回、マーケットでの発表を予定。（デジマ勉強会のおまけ。２０分以内。これまでのまとめ。詳細はwikiで。）　　
* 各会のテーマとなった手法のインプットデータ、アウトプット、コスト、精度、その他の特徴などをまとめとして、wikiに記す。  
* 最後には次週予告。  

## 各章の概要
* **第1章 Excelの基本**  
ソルバーや配列の使い方についての解説

* **第2章 クラスター分析その1：K-Means法による顧客分類**  
DMへのレスポンスによって、顧客を複数のグループに分類する

* **第10章 R**  
Rの使い方について解説

## wiki編集のコツ
* 改行は半角スペース二つ

* コードを張り付ける場合は、頭に以下の文字（> + 空白5つ）を付けると良い。（空白は下線で表現）  
">_____"


## GitHub標準テンプレートメモ（他プロジェクトのメモを転用）

### ◆ 段落

文の後ろに半角スペース✖2を挿入

改行  
テスト

### ◆ 引用

引用箇所の最初に「>」を挿入

> 引用サンプル

### ◆ ソースコード

　(```)でコードを囲う

```
object HelloWorld {
  def main(args: Array[String]): Unit = {
    System.out.println("Hello, Scala!")
  }
}
```

### ◆ 番号なしリスト　

　先頭に「 * 」、もしくは「 _ 」を付ける (後ろに半角スペース必須)

* サンプル１
* サンプル２
* サンプル３

### ◆ 番号付きリスト

　先頭に番号を付与

1. サンプル１
2. サンプル２
3. サンプル３

### ◆ 入れ子リスト

　「*」を先頭に付与、その下のリストは「ダブルスペース＋ *」

1. Sample 1
  1. child 1
  2. child 2
2. Sample 2
  * child 3
    * child4
3. Sample 3

### ◆ インライン記述

テキストを「 ` 」で囲む

This is `a pen`.

### ◆ リンク

*URLをそのまま記載する
*特定の文字にリンクを付ける場合は、文字を「 [ ] 」で囲み、その後ろに「 ( ) で囲ったリンク」を記述

https://guides.github.com/

[https](https://guides.github.com/)://guides.github.com/

### ◆ 取り消し線

「 ~~ 」で囲む

~~Mistaken text.~~


### ◆ テーブル

First Header  | Second Header
------------- | -------------
Content Cell  | Content Cell
Content Cell  | Content Cell

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

| Name | Description          |
| ------------- | ----------- |
| Help      | Display the help window.|
| Close     | Closes a window     |

| Name | Description          |
| ------------- | ----------- |
| Help      | ~~Display the~~ help window.|
| Close     | _Closes_ a window     |

| Left-Aligned  | Center Aligned  | Right Aligned |
| :------------ |:---------------:| -----:|
| col 3 is      | some wordy text | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |