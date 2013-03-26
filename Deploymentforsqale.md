sqale.jp に hiki を用いてるびまのサイトを構築する手順です。

# sqale にアクセスする準備をする

 * sqale.jp に rubima アカウントでログインする(ログイン情報はるびま編集部の誰かに聞く)
 * sqale.jp のダッシュボードからアクセス用の秘密鍵をダウンロードする
 * .ssh/config に以下の内容を書く、なんでこんな事をしているかというと sqale ではコラボレータ機能というものはまだ無く、個人で sqale を使っている場合であっても、rubima アカウントで git push できるようにするため。

```
Host sqale-rubima
  HostName gateway.sqale.jp
  User sqale
  Port 2222
  IdentityFile ~/.ssh/rubima.id_rsa
```

 * Mac とかで .ssh/id_rsa の接続が残っている場合があるので ```unset SSH_AUTH_SOCK``` を実行する
 * ```ssh sqale-rubima``` でログインできることを確認しておしまい

# sqale に hiki をデプロイする

 * hiki を sqale 用にカスタマイズする

```
$ git clone git://github.com/hiki/hiki.git
$ cd hiki
$ git checkout -b deploy
```

 * Procfile を以下の内容に書き換える

```
app: bundle exec thin --socket /var/run/app/app.sock -R hiki.ru start
```

 * ```mkdir public; git mv theme public/theme``` する
 * 以下の内容を postinstall というファイルでルート(Gemfile があるうフォルダ)に保存する
```
#!/bin/sh

set -e
ln -s /home/sqale/etc/hikiconf.rb /home/sqale/current/hikiconf.rb
ln -s /home/sqale/etc/rubima /home/sqale/current/public/theme/rubima
```
 * コミットする
 * remote に sqale を追加してデプロイする

```
$ git remote add sqale ssh://sqale@sqale-rubima:2222/rubima/rubima.git
$ git push sqale deploy:master
```

# sqale にログインして hiki の設定を行う

手元のブランチに全部入れてしまってもいいけど、git で変更するのは最小にしてできるだけ sqale 上でデータを用意するようにする。

 * ```ssh sqale-rubima``` で sqale にログイン
 * 必要なディレクトリを作る

```
 $ mkdir etc
 $ cd etc
 $ cp ~/current/hikiconf.rb.sample hikiconf.rb
 $ git clone git://github.com/rubima/hiki-theme.git rubima
 $ git clone git://github.com/rubima/hiki-plugin.git plugin
```

 * hikiconf.rb の内容を書き換えます。内容は sqale にログインするなりして確認してください。
