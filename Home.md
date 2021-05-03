Welcome to the rails-6.1-tools wiki!

config/routes.rb

```
Rails.application.routes.draw do
  get "/articles", to: "articles#index"

  # For details on the DSL available within this file, see https://guides.rubyonrails.org/routing.html
end
```

create controller

```
bin/rails generate controller ${name} index --skip-routes
```


test

```
bundle install
rails g minitest:install # MiniTest の初期化

# すでにコントローラやモデルを作成していた場合
# 対応するコマンドでそのファイル用のテストのファイルを作成
rails g minitest:controller home

rails g --help # 使用可能なコマンドを確認
rails g --help | grep minitest # MiniTest 関連のコマンドを検索して表示

rake test # テスト実行 (Rails のバージョンが新しければ rails test でも可)
```