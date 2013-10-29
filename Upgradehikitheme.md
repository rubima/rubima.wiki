# るびまの hiki テーマを修正する方法

るびま独自の hiki のテーマは https://github.com/rubima/hiki-theme で管理しています。テーマを修正する場合は hiki-theme リポジトリに対して行ってください。

## 更新したテーマをデプロイする

事前に [[sqale にアクセスする準備|AccessToSqale]] をします。

```shell
$ ssh sqale-rubima
$ cd /home/sqale/etc/rubima 
$ git pull --rebase
```

これで新しいテーマが反映されます。
