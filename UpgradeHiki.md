sqale.jp にデプロイ済み hiki を更新する方法です。

# sqale にアクセスする準備をする

 * sqale.jp に rubima アカウントでログインする(ログイン情報はるびま編集部の誰かに聞く)
 * sqale.jp のダッシュボードから自分がアクセスするための秘密鍵を新規作成する、誰が使っているかわかるようにしてください。(自動的にダウンロードされる)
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
