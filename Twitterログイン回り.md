###### ログイン管理用テーブルの作成
```
rails g model user provider uid
```

###### 認証画面へ遷移
ツイッターの画面へ飛ぶURLはバージョンによりけりみたい。  自分の場合これだった
```
user_twitter_omniauth_authorize_path
```

###### 認証コールバックの受け取り
コントローラーを作る。  Viewは要らないので手作り
```
app/controllers/user/omniauth_callbacks_controller.rb
```
providerと同じ名前のアクションを用意する（ここではtwitter）  記述内容は以下を参照
http://qiita.com/cigalecigales/items/f4274088f20832252374



