Apacheで他のHTTPサイトを自分のサイトのように表示してみた

## 実行環境
 * AWS EC2インスタンス(Amazon Linux 64bit)
 * httpd.x86_64 2.2.23-1.25.amzn1

## 実行手順(mod_ext_filter利用)
 1. Apacheインストール
```
$ sudo yum -y install httpd
```
 1. /etc/httpd/conf.d/test.confを以下のように設定
  * リバースプロキシでec2へのアクセスをexample.comに
  * mod_ext_filterでレスポンスボディをフィルタリング
```
ExtFilterDefine fixtext mode=output \
cmd="/bin/sed s/example\.org/ec2-XXX.XXX.XXX.XXX\.ap-northeast-1\.compute\.amazonaws\.com/g"

<VirtualHost *:80>
  RewriteEngine on
  RewriteRule ^(.*) http://example.com$1 [P,L]
  ProxyPassReverse / http://example.com/
  SetOutputFilter fixtext

  <Proxy *>
    Order allow,deny
    Allow from all
  </Proxy>
</VirtualHost>
```
 1. Apache起動
 1. example.com部分を実際に存在するサーバーに置き換えてEC2にアクセス
  * 実際に存在するサーバーが返すレスポンスが表示される
  * レスポンスの中身のホスト名が書き換えられている

## 実行手順(mod_proxy_html利用)
 1. Apacheとmod_proxy_htmlインストール
```
$ sudo yum install -y httpd  mod_proxy_html
```
 1. /etc/httpd/conf.d/test.confを以下のように設定
```
<VirtualHost *:80>
  RewriteEngine On
  ProxyHTMLEnable On
  RewriteRule ^(.*) http://example.com$1 [P,L]
  ProxyPassReverse / http://example.com/
  ProxyHTMLURLMap http://example¥.com/ / [R,x,l,e,c]

  <Proxy *>
    Order allow,deny
    Allow from all
  </Proxy>
</VirtualHost>
```
 1. その後の手順は実行手順(mod_ext_filter利用)と同じ
  * javascriptの中は書き換えられない？(未確認)

## client -> http -> proxy -> https -> serverアクセス
 * mod_sslをインストールしておいて、以下のような設定
```
<VirtualHost *:80>
  RewriteEngine On
  SSLProxyEngine on

  RewriteRule ^(.*)$ https://example.com$1 [P,L]

  <Proxy *>
    Order allow,deny
    Allow from all
  </Proxy>
</VirtualHost>
```

## 参照サイト
 * [長月の夜 | mod_proxy_html](http://shinshu.fm/MHz/78.55/archives/0000128689.html)