# るびまHikiの作り方

るびまを動かしているサービスが2017年5月末に終了予定ということから、別のサービスに移行する必要が出てきました。
このページでは現状のるびまをVPSなどで動かす方法をメモしておきます。

## 準備

### Rubyのインストール

```
$ git clone https://github.com/rbenv/rbenv.git ~/.rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.zshrc
$ echo 'eval "$(rbenv init -)"' >> ~/.zshrc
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

### 2.4.xでのエラーの内容について

```
cannot load such file -- xmlrpc/server
```

## Hikiの環境構築

```
$ mkdir rubima_hiki
$ cd rubima_hiki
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
> @data_path       = '/Users/miyohide/work/rubima_hiki/hiki/data'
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
> @options['sp.path'] = ['/Users/miyohide/work/rubima_hiki/hiki/misc/plugin', '/Users/miyohide/work/rubima_hiki/hiki/etc/plugin']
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
$ mkdir ~/rubima_hiki/hiki/data/cache
$ cp -r amazon ~/rubima_hiki/hiki/data/cache
$ cp -r attach ~/rubima_hiki/hiki/data/cache
$ cp -r attach_rb attach ~/rubima_hiki/hiki/data/cache
$ cd ..
$ cp hiki.conf ~/rubima_hiki/hiki/data/
```
## 起動

```
$ bundle exec rackup hiki.ru
```

これで起動はするが、プラグインのインストールが出来ていないので、
色々と動かない。例えば、検索窓はでない。

## プラグインの選択

以下のプラグインを選択する（`hiki.conf`のコピーで必要ないかも）。

- amazon.rb
- analytics.rb
- ansisys.rb
- atom_feed.rb
- attach.rb
- attach_color_keywords.rb
- attach_expandimg.rb
- attach_html.rb
- attach_pre.rb
- attach_rb.rb
- backnumber.rb
- clear-float.rb
- diffmail.rb
- disabled-bbs.rb
- disabled-comment.rb
- disabled-trackback.rb
- edit_user.rb
- entityref.rb
- favicon.rb
- footnote.rb
- hide_menu.rb
- hikidoc_pre.rb
- history.rb
- html_tags.rb
- keyword.rb
- logo.rb
- oembed.rb
- rename.rb
- search.rb
- show_plugins.rb
- social_buttons.rb
- src.rb
- youtube.rb
