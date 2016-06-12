## 概要
質問情報を表すクラス。
このクラスのインスタンスはRealmによって永続的に保存するため、RealmObjectを継承する。

## メンバ変数

### int id
質問を識別するためのID。
プライマリキー。

### boolean isOwn
端末のユーザ自身の投稿か否かを表す。

### String title
質問の見出しとなるタイトル。
文字数制限あり。

### String content
質問の詳細。

### RealmList<Answer> answers
質問に対する回答(コメント）のリスト。


## 公開メソッド

### static boolean setTimestamp(String timestamp)
* 引数
  * timestamp... 更新した時のタイムスタンプ。
* 返り値... 成功したときはtrue、失敗すればfalse。

最後に更新した時刻を、[[Preference]]で保存する。
保存する時のキーは、"question_latest_at"とする。


### static String getTimestamp()
*　返り値... 取得したタイムスタンプ。もし存在しなかったり取得に失敗すればnull。

最後に更新した時刻を、[[Preference]]で取得する。
取得する時のキーは、"question_latest_at"とする。


## その他
[[Preference]]の取得は必ず[[ServiceLocator]]から。

公開メソッドに関して、各プロパティのゲッタセッタは省略しているが、これも実装すること。