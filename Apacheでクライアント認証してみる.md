## 環境
 * Amazon Linux AMI 2012.09 64bit
 * httpd-2.2.23-1.25.amzn1.x86_64
 * mod_ssl-2.2.23-1.25.amzn1.x86_6
 * openssl-1.0.0j-1.43.amzn1.x86_64

## 手順

### 前準備
 1. ec2起動
```
$ sudo yum update -y
$ sudo yum install http mod_ssl openssl openssl-devel -y
```
 1. httpd設定
```
$ echo "aaa" | sudo tee /var/www/html/index.html

$ sudo cp /etc/httpd/conf.d/ssl.conf{,.org}
$ sudo vi /etc/httpd/conf.d/ssl.conf
# => VirtualHost部分を削除

$ sudo vi /etc/httpd/conf.d/test.conf
$ sudo cat /etc/httpd/conf.d/test.conf
<VirtualHost *:80>
  DocumentRoot /var/www/html
</VirtualHost>

$ sudo /etc/init.d/httpd start
```
 1. http://[ec2のPublicDNS名]アクセス
  * => aaaページ表示

### SSL設定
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
  * => server.crtをブラウザに取り込んでおいて認証しておくとaaa表示
  * ※ firefoxなら設定 => 「詳細」 => 「暗号化」 => 「証明書を表示」 => 「サーバ証明書」でserver.crtを読み込み「信頼性を設定」で信頼するよう設定しておく

### クライアント認証設定
 1. 自己CA証明書作成
```
$ sudo mkdir -p /etc/pki/example/newcerts
$ cd /etc/pki/example/
$ echo "01" | sudo tee serial
$ sudo touch index.txt
$ sudo cp /etc/pki/tls/openssl.cnf openssl_ca.cnf
$ sudo sed -i -e "s|^dir.*# Where everything is kept|dir\t\t= /etc/pki/example\t# Where everything is kept|g" openssl_ca.cnf
$ sudo openssl req -new -x509 -keyout cakey.pem -out cacert.pem -days 3560 -config openssl_ca.cnf
# => password: passwordに

# => 以下のような感じで入力
Country Name (2 letter code) [XX]:JP
State or Province Name (full name) []:Tokyo
Locality Name (eg, city) [Default City]:
Organization Name (eg, company) [Default Company Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (eg, your name or your server's hostname) []:www.example.com
Email Address []:
```
 1. クライアント証明用のファイル準備
```
$ sudo mkdir Client
$ cd Client/
$ sudo openssl genrsa -out client.key 1024
$ sudo openssl req -new -key client.key -out client.csr -sha1

Country Name (2 letter code) [XX]:JP
State or Province Name (full name) []:Tokyo
Locality Name (eg, city) [Default City]:
Organization Name (eg, company) [Default Company Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (eg, your name or your server's hostname) []:www.example.com
Email Address []:

$ sudo cp ../openssl_ca.cnf .
$ sudo sed -i -e "s|^private_key\t*=.*$|private_key\t= \$dir/cakey.pem\t\t# The private key|g" openssl_ca.cnf
$ sudo sed -i -e "s|^# nsCertType = client, email$|nsCertType = client, email|g" openssl_ca.cnf
$ sudo openssl ca -config openssl_ca.cnf -out client.crt -infiles client.csr
$ sudo openssl pkcs12 -export -in client.crt -inkey client.key -certfile ../cacert.pem -name www.example.com -caname www.example.com -out pom.p12
```
 1. httpd設定クライアント認証対応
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

  SSLCACertificatePath /etc/pki/example
  SSLCACertificateFile /etc/pki/example/cacert.pem
  SSLVerifyClient require
</VirtualHost>
$ sudo /etc/init.d/httpd restart
```
 1. https://[ec2のPublicDNS名]アクセス
  * => pom.p12をブラウザに取り込んでおくとaaa表示
  * ※ firefoxなら設定 => 「詳細」 => 「暗号化」 => 「証明書を表示」 => 「あなたの証明書」でpom.p12を読み込む

### クライアント証明用のファイル準備(簡易バージョン)
 1. サーバー設定
```
$ mkdir tmp
$ cd tmp
$ openssl genrsa -out client.key 1024
$ openssl req -new -key client.key -out server.pem -sha1
$ openssl x509 -in client.pem -out client.crt -req -signkey client.key -days 365 -sha1
$ chmod 400 client.crt
$ sudo mkdir /cert
$ sudo cp client.crt /cert
$ openssl pkcs12 -export -inkey client.key -in client.crt -out client.p12

$ sudo vi /etc/httpd/conf.d/test.conf
$ sudo cat /etc/httpd/conf.d/test.conf
<VirtualHost *:443>
  DocumentRoot /var/www/html

  SSLEngine on
  SSLProtocol all -SSLv2
  SSLCipherSuite ALL:!ADH:!EXPORT:!SSLv2:RC4+RSA:+HIGH:+MEDIUM:+LOW
  SSLCertificateFile /etc/pki/tls/certs/server.crt
  SSLCertificateKeyFile /etc/pki/tls/private/server.key

  SSLCACertificateFile /cert/client.crt
  SSLVerifyClient require
</VirtualHost>
$ sudo /etc/init.d/httpd restart
```
 1. https://[ec2のPublicDNS名]アクセス
  * => client.p12をブラウザに取り込んでおくとaaa表示

## 参照サイト
 * [Redmine(Apache+passenger) での SSL(自己署名) の設定 - hogehoge foobar Blog Style5](http://d.hatena.ne.jp/mrgoofy33/20110209/1297262978)
 * [黒ぶちメガネのblog » Blog Archiv » Apacheのクライアント認証をしてみた。](http://www.kurobuti.com/blog/?p=3205)
 * [Apache-sslでクライアント認証](http://park12.wakwak.com/~vfr/debian/web/apache-ssl/index.html)