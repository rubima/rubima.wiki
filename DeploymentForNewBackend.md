# るびまHikiの作り方

## はじめに

るびまを動かしているサービスが2017年5月末に終了予定ということから、別のサービスに移行する必要が出てきました。
このページでは現状のるびまをVPSなどで動かす方法をメモしておきます。

## 環境

さくらのVPSを使って構築しました。デフォルトでCentOS 6.xが入っているのでその上で作業しました。

- CentOS 6.x(64bit）

## 準備

### ユーザの作成

とりあえず、`rubima`ユーザを使って動かすことにする。

```
$ sudo useradd rubima
$ sudo passwd rubima
```

### Rubyのインストール

```
$ git clone https://github.com/rbenv/rbenv.git ~/.rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
$ sudo yum install -y gcc bzip2 openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel
$ git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
$ rbenv install 2.3.4
$ rbenv global 2.3.4
$ gem install bundler --no-doc
```

### MySQLのインストール

```
$ wget http://dev.mysql.com/get/mysql-community-release-el6-5.noarch.rpm
$ sudo rpm -Uvh mysql-community-release-el6-5.noarch.rpm
$ sudo yum --enablerepo=mysql56-community install mysql-community-server mysql-devel
$ sudo service mysqld start
$ /usr/bin/mysql_secure_installation
```

### MySQLのデータベース作成

```
$ mysql -u root -p
mysql> create database rubima character set utf8 collate utf8_bin;
mysql> CREATE USER 'rubima'@'localhost' IDENTIFIED BY 'パスワード';
mysql> GRANT ALL PRIVILEGES ON rubima.* TO 'rubima'@'localhost';
mysql> FLUSH PRIVILEGES;
```
## Rubyのバージョン変更

Ruby 2.4.xで動かしたいところだが、今のところエラーが出て上手く動かないので、
2.3.x系で動かす。

```
$ rbenv local 2.3.4
```

## Hikiの環境構築

ここでは、`rubima/hiki`を使って構築していますが、`unicorn`を使ったものを`miyohide/hiki`で作ったのでそれを使ったほうが楽かも。

```
$ cd
$ git clone https://github.com/rubima/hiki.git
$ cd hiki
$ mkdir etc
$ cd etc
$ git clone https://github.com/rubima/hiki-plugin.git plugin
$ cd ..
$ mkdir theme
$ cd theme
$ git clone https://github.com/rubima/hiki-theme.git rubima
$ cd ..
$ cp hikiconf.rb.sample hikiconf.rb
$ bundle install --path bundle
```

## Hikiの設定ファイル編集

```
$ vim hikiconf.rb
```

設定内容は以下の通り。

```diff
$ diff hikiconf.rb.sample hikiconf.rb
13c13
< @data_path       = 'path to data'
---
> @data_path       = '/home/rubima/hiki/data'
54c54
< @theme           = 'hiki'
---
> @theme           = 'rubima'
56c56
< @theme_url       = 'theme'
---
> @theme_url       = 'theme/rubima/rubima.css'
139c139,146
< # @options['amazon.aid'] = 'amazon-01'
---
> # @options['amazon.aid'] = 'amazon-01'
> @options['sp.path'] = ['/home/rubima/hiki/misc/plugin', '/home/rubima/hiki/etc/plugin']
> @options['attach.cgi_name'] = 'attach'
> @database_type = 'rdb'
> @database_url = 'mysql2://ユーザ名:パスワード@localhost/データベース名'
> @database_wiki = '.RubiMa'
> @repos_type = 'rdb'
> @repos_root = 'mysql2://ユーザ名:パスワード@localhost/データベース名'
$
```

## MySQLデータのインポート

```
$ mysql -u ユーザ名 -p DB名 < バックアップ.sql
```

## 過去データを元に戻す

```
$ tar xzf data.tar.gz
$ cd data/cache
$ mkdir ~/hiki/data/cache
$ cp -r amazon ~/hiki/data/cache
$ cp -r attach ~/hiki/data/cache
$ cp -r attach_rb attach ~/hiki/data/cache
$ cd ..
$ cp hiki.conf ~/hiki/data/
```
## とりあえずの起動

```
$ bundle exec rackup hiki.ru
```

## service化

unicornを使ってhikiを動かす場合は、次のような設定ファイルを`/etc/init.d/unicorn_hiki`として保存する。

```sh
#!/bin/sh

### BEGIN INIT INFO
# Provides:          unicorn
# Required-Start:    $all
# Required-Stop:     $all
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: starts the unicorn app server
# Description:       starts unicorn using start-stop-daemon
### END INIT INFO

set -e

USAGE="Usage: $0 <start|stop|restart|upgrade|rotate|force-stop>"

# app settings
USER="rubima"
APP_NAME="hiki"
APP_ROOT="/home/$USER/$APP_NAME"
ENV="production"

# environment settings
PATH="/home/$USER/.rbenv/shims:/home/$USER/.rbenv/bin:$PATH"
CMD="cd $APP_ROOT && /home/$USER/.rbenv/shims/bundle exec unicorn -c $APP_ROOT/config/unicorn.rb -E $ENV -D $APP_ROOT/hiki.ru"
PID="$APP_ROOT/shared/pids/unicorn.pid"
OLD_PID="$PID.oldbin"

# make sure the app exists
cd $APP_ROOT || exit 1

sig () {
  test -s "$PID" && kill -$1 `cat $PID`
}

oldsig () {
  test -s $OLD_PID && kill -$1 `cat $OLD_PID`
}

case $1 in
  start)
    sig 0 && echo >&2 "Already running" && exit 0
    echo "Starting $APP_NAME"
    su - $USER -c "$CMD"
    ;;
  stop)
    echo "Stopping $APP_NAME"
    sig QUIT && exit 0
    echo >&2 "Not running"
    ;;
  force-stop)
    echo "Force stopping $APP_NAME"
    sig TERM && exit 0
    echo >&2 "Not running"
    ;;
  restart|reload|upgrade)
    sig USR2 && echo "reloaded $APP_NAME" && exit 0
    echo >&2 "Couldn't reload, starting '$CMD' instead"
    $CMD
    ;;
  rotate)
    sig USR1 && echo rotated logs OK && exit 0
    echo >&2 "Couldn't rotate logs" && exit 1
    ;;
  *)
    echo >&2 $USAGE
    exit 1
    ;;
esac
```

あとは、`sudo service unicorn_hiki start`で起動できる。

## nginxのセットアップ

### インストール

```
$ sudo yum install nginx
```

### nginxの設定変更

`/etc/nginx/nginx.conf`を編集して、実行ユーザを`rubima`に変更する

```
user nginx;
```

を

```
user rubima;
```

に変更すればOK。

その後、`/etc/nginx/conf.d/default.conf`を次のように編集する。

```
upstream rackapp {
  server unix:/home/rubima/hiki/shared/sockets/unicorn.sock fail_timeout=0;
}

server {
    listen       80 default_server;
    listen       [::]:80 default_server;
    server_name  localhost;

    # Load configuration files for the default server block.
    include /etc/nginx/default.d/*.conf;

    location / {
        proxy_pass http://rackapp;
    }

    error_page 404 /404.html;
        location = /40x.html {
    }

    error_page 500 502 503 504 /50x.html;
        location = /50x.html {
    }

}
```

これでOK。
