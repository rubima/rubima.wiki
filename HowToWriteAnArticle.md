るびま用記事の書き方です。

## 概要

- Markdown形式です。
- https://github.com/rubima/magazine.rubyist.net/pull/221
  こんな感じで、rubima/magazine.rubyist.net にPull Requestを作成してもらう形です。
  - マージはリリース直前に行われます。
- ファイル名は、`articles/0060/_posts/2019-08-18-0060-RailsGirlsTokyo12thReport.md` のようにします。
- 画像は、`images/0060-RailsGirlsTokyo12thReport/opening.JPG` のようにimages以下に記事ごとのディレクトリを作ってその下に置きます。

## .mdについて

- 冒頭は以下のようにしてください。
  ```
  ---
  layout: post
  title: Rails Girls Tokyo 12th レポート         # 記事タイトル(フル)
  short_title: Rails Girls Tokyo 12th レポート   # 記事タイトル(サイドバー用)
  tags: 0060 RailsGirlsTokyo12thReport         # 号数、記事名(地域Ruby会議レポートのみ、「regionalRubyKaigi」とする)
  post_author: chinatz_                        # 著者名(ハンドル可)
  created_on: 2019-08-10                       # リリース予定日
  ---
  {% include base.html %}
  
  # はじめに
  ![opening]({{base}}{{site.baseurl}}/images/0060-RailsGirlsTokyo12thReport/opening.JPG)
  ...
  ```
- 記事末に `# 著者について` を書いてください。


