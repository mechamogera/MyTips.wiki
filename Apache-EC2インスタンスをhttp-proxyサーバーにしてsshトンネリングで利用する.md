ローカルネットワークの環境(socksプロキシで外部へのssh可能)から外部へのwebサイトを閲覧してみる

## 手順
 1. ec2インスタンス作成
 1. ec2インスタンスでhttp proxyサーバー設定
```
$ sudo yum -y install httpd
$ sudo vi /etc/httpd/conf/httpd.conf
# => 以下の行の#を外す
<IfModule mod_proxy.c>
ProxyRequests On
...
</IfModule>
$ sudo /etc/init.d/httpd start
```
 1. sshトンネリング
  * ローカルなマシンで以下を実施
```
ssh -L 10080:localhost:80 [ec2のDNS名]
```
 1. ブラウザの設定
  * ローカルなマシンのブラウザでhttp proxyでlocalhost:10080を利用するように設定