## 環境
 * [[Apacheでクライアント認証してみる]]で作成した環境

## 手順
 1. httpd設定
  * /etc/httpd/conf.d/test.confを以下のようにする
```
<VirtualHost *:443>
  DocumentRoot /var/www/html

  SSLEngine on
  SSLProtocol all -SSLv2
  SSLCipherSuite ALL:!ADH:!EXPORT:!SSLv2:RC4+RSA:+HIGH:+MEDIUM:+LOW
  SSLCertificateFile /etc/pki/tls/certs/server.crt
  SSLCertificateKeyFile /etc/pki/tls/private/server.key

  SSLVerifyClient optional
  SSLCACertificateFile /etc/pki/example/cacert.pem

  <Directory /var/www/html>
    Options FollowSymLinks
    AllowOverride None
    Order allow,deny
    allow from all

    SSLRequire (%{REMOTE_ADDR} =~ m/^192\.168\.0\.1$/) \
                or \
               (%{SSL_CLIENT_VERIFY} eq "SUCCESS")
  </Directory>
</VirtualHost>
```
 1. httpd再起動
 1. 192.168.0.1からアクセス
  * => OK:クライアント証明書の設定無しで閲覧可能
 1. 192.168.0.1以外からアクセス
  * => OK:以下のようなRubyスクリプトで閲覧可能
```
require 'net/https'

p12 = OpenSSL::PKCS12.new(File.read('/etc/pki/example/Client/pom.p12'), "")

https = Net::HTTP.new("www.example.com", 443)
https.use_ssl = true
https.verify_mode = OpenSSL::SSL::VERIFY_NONE
https.key = p12.key
https.cert = p12.certificate

res = https.get("/")
p res
p res.body
```

## 参照サイト
 * [Apache2.2でリモートアドレスベースでの制限 "または" SSLクライアント証明書による認証を行う - terazzoの日記](http://d.hatena.ne.jp/terazzo/20120423/1335133206)
 * [クライアント証明書の作り方 - 日々雑記](http://y-yagi.tumblr.com/post/18179788088)