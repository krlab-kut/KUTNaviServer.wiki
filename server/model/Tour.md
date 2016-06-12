## 概要

ツアーに関するデータを表す。

## 定数
### ツアーID
* CS_ID
* CC_ID
* IH_ID
* IM_ID


## 内部クラス
### Element
メンバ変数
* String time（例: ”12:00”）
* String content（例: ”栗原研究室実演会”）
* String place（例: ”A360")

タイムテーブルの、ひとつの要素を表す。

## 公開メソッド

### static Tour getFromTourId(int id)
* 引数
  * id... 取得したいツアー（専攻）のID
* 戻り値... 引数で指定したツアーのデータ

引数でとったidに対応するツアーのデータを返す。

使い方
```
Tour t = Tour.getTourFromId(Tour.CS_ID);
```

### String getTitle()
* 戻り値... ツアーのタイトル。（例: ”iH系ツアー”）

### String getSubject()
* 戻り値... 専攻名。（例: ”情報と人間専攻”）

### Tour.Element[] getTimetable()
* 戻り値... タイムテーブル

### android.graphics.Color getColor()
* 戻り値... 文字色などに使う色

### android.graphics.Bitmap getIcon()
* 戻り値... アイコン



## 備考
### 実装について
Tour.getFromTourIdが初めて実行されたときに全てのツアーのデータを[[tourdata.json]]からロードし、
staticのTour配列に保存しておく。
二回目以降の呼び出しは、その配列の要素を返す。