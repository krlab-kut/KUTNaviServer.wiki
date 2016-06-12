## questionsコントローラ

### アクション

#### index
- 内容
  + 質問情報取得
- 動作
  + check_uuidを実行
  + 受け取ったタイムスタンプより新しい質問情報を絞り込む
  + check_uuidから割り出したuser.idを持つ質問とそうでない質問とに分けて整形して返す

#### create
- 内容
  + 質問情報登録
- 動作
  + check_uuidを実行
  + 受け取った質問情報を登録する

#### destroy
- 内容
  + 質問情報削除
- 動作
  + check_uuidを実行
  + 削除対象の質問情報を削除する
  + DletedQuestionに削除した質問情報のIDを登録する
