# Sqale上のMySQLのバックアップを取る

るびまはSqale上で動いており、そのデータはSqaleが提供しているMySQL上に保存しています。そのバックアップをとる方法を記します。

## 1. MySQLの接続情報を取得する

Sqale上のMySQLに接続する情報は、Sqaleにログイン後のダッシュボードに記されています。この接続情報をメモっておいてください。

## 2. SSHでログインする

https://github.com/rubima/rubima/wiki/AccessToSqale を参照してください。

## 3. ダンプ取得コマンドを打つ
Sqaleのサポートにあるようにmysqldumpコマンドを発行します。

https://sqale.jp/support/manual/db-backup-restore#mysql-dump

我々は、↑に記載のコマンドにちょっと工夫して、次のようなコマンドを発行しています（`-A`オプションは、すべてのテーブルのダンプを取得するという意味）。

```
mysqldump -A -h ホスト名 -u ユーザ名 -pパスワード > ~/backup/$(date +"%Y-%m-%d_%H%M").sql
```

これで、`~/backup/`以下に日付・時間 + ".sql"という名前のダンプファイルが出力されます。

## 4. 手元に持ってくる

上記、3. で得られたダンプファイルを~/public/以下にコピーし、すぐ別のターミナルで

```
cp ~/backup/3.で得られたダンプファイル名 ~/public/
wget http://magazine.rubyist.net/3.で得られたダンプファイル名 
```

で取得します。

## 5. ファイルを消す

上記4. で`~/public`にコピーしたダンプファイルを削除します。
