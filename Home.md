# 本プロジェクトについて

小槌.net のサイトを構築するためのソース一式です。

* 小槌.net はGitHub Pagesで運用しており、運用のためのソースコードは Jekyll で生成しています。
* 利用している jekyll-whiteglass テーマが利用している jekyll-archives を GitHub Pages がサポートしていないため、jekyll ブランチのコードを使って TravisCI でビルドしてソースを master に入れる方法をとっています。(
 https://github.com/yous/whiteglass/issues/18#issuecomment-354937565 )

# ローカル開発環境の作り方

* clone する
* jekyll ブランチをチェックアウト
* Ruby とか gemset を必要に応じて設定。
* gem install bundler
* bundle

# 作業の仕方

> bundle exec jekyll serve

でビルドしてサーバを立ち上げると http://localhost:4000/ で確認できる
