作成中

## 環境
 * Amazon Linux AMI 2012.09 64bit
 * httpd-2.2.23-1.25.amzn1.x86_64
 * mod_ssl-2.2.23-1.25.amzn1.x86_6
 * openssl-1.0.0j-1.43.amzn1.x86_64

## 手順
 1. ec2起動
```
$ sudo yum update -y
$ sudo yum install http mod_ssl openssl openssl-devel -y
```
 1. httpd設定
```
$ echo "aaa" | sudo tee /var/www/html/index.html
$ sudo vi /etc/httpd/conf.d/test.conf
$ sudo cat /etc/httpd/conf.d/test.conf
<VirtualHost *:80>
  DocumentRoot /var/www/html
</VirtualHost>
$ sudo /etc/init.d/httpd start
```
 1. http://[ec2のPublicDNS名]アクセス
  * => aaaページ表示
 1. ssl設定
```
$ mkdir tmp
$ cd tmp
$ openssl genrsa -out server.key 1024
$ openssl req -new -key server.key -out server.pem -sha1
$ openssl x509 -in server.pem -out server.crt -req -signkey server.key -days 365 -sha1
$ chmod 400 server.crt server.key server.pem
$ sudo cp server.crt /etc/pki/tls/certs/
$ sudo cp server.key /etc/pki/tls/private/
```
 1. httpd設定ssl対応
```
$ sudo vi /etc/httpd/conf.d/test.conf
$ sudo cat /etc/httpd/conf.d/test.conf
<VirtualHost *:443>
  DocumentRoot /var/www/html

  SSLEngine on
  SSLProtocol all -SSLv2
  SSLCipherSuite ALL:!ADH:!EXPORT:!SSLv2:RC4+RSA:+HIGH:+MEDIUM:+LOW
  SSLCertificateFile /etc/pki/tls/certs/server.crt
  SSLCertificateKeyFile /etc/pki/tls/private/server.key
</VirtualHost>
$ sudo /etc/init.d/httpd restart
```
 1. https://[ec2のPublicDNS名]アクセス
  * => 証明書を認証するとaaa表示