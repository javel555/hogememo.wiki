Welcome to the hogememo wiki!

## 機能一覧
### トップページ
- トップページ `GET / Home#index`
- ツイッターでログイン
### ユーザーページ
- スクラップしたツイート一覧 `GET /[username] Memo#index`
- タグ検索 `GET /[username]?search=[tag] Memo#index`
### 管理ページ
- 取り込み済ツイート一覧 `GET /edit/`
- ツイート検索 `GET /edit/tweet`
- ツイート取り込み `POST /edit/tweet`
- ツイート削除 `DELETE /edit/tweet`
- タグ付け `POST /edit/tag`
- タグ解除 `DELETE /edit/tag`
- タグ一覧参照 `GET /edit/taglist`

## Gems
#### common
- mysql2
- dotenv-rails
- devise
- omniauth-twitter
- slim-rails
- sass-rails
- acts-as-taggable-on
- kaminari
- rails_autolink
#### development
- rails_best_practices
- bullet
- pry-byebug
- pry-rails
