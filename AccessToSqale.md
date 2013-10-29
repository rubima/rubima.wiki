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
  IdentitiesOnly yes
```

 * `ssh sqale-rubima` でログインできることを確認しておしまい
