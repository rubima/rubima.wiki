# るびまに独自の hiki プラグインを追加する方法

るびまに独自に追加している hiki のプラグインは https://github.com/rubima/hiki-plugin で管理しています。plugin を追加したり、プラグインをアップグレードする場合は hiki-plugin リポジトリに対して行ってください。

## 更新したプラグインをデプロイする

事前に [[sqale にアクセスする準備|AccessToSqale]] をします。

```shell
$ ssh sqale-rubima
$ cd /home/sqale/etc/plugin 
$ git pull --rebase
```

更新の場合はこれで新しいプラグインが有効になります。追加の場合はるびま hiki の管理画面から有効にしてください。