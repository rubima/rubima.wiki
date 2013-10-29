sqale.jp にデプロイ済み hiki を更新する方法です。

事前に [[sqale にアクセスする準備|AccessToSqale]] をします。

# hiki/hiki を sqale のるびま用 hiki にマージしてデプロイする

 * hiki/hiki から sqale にデプロイするためのブランチを作成する

```sh
$ git clone git://github.com/hiki/hiki.git
$ cd hiki
$ git remote add sqale ssh://sqale-rubima/rubima/rubima.git
$ unset SSH_AUTH_SOCK
$ git fetch sqale
$ git branch deploy sqale/master
```

これで master ブランチは hiki/hiki の master, deploy ブランチは sqale の master となります。今後は hiki 本体の不具合であれば、master ブランチで修正したのち、deploy ブランチへマージ、もしくは cherry-pick を行い

```sh
$ git push sqale deploy:master
```

上のコマンドで反映させることが可能となります。
