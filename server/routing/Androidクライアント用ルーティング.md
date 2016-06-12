## Androidクライアント用ルーティング

内容|Verb|URI Pattern|Controller#Action
:--|:--|:--|:--
位置情報登録|POST|/user|users#update
混雑情報取得|GET|/user|users#show
最新情報取得|GET|/information|informaton#index
質問情報取得|GET|/questions|questions#index
質問情報登録|POST|/questions|questions#create
質問情報削除|DELETE|/questions|questions#delete
鳴子情報取得|GET|/naruko|narukos#index
鳴子情報登録|POST|/naruko|natukos#create
