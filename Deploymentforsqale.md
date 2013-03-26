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

# 