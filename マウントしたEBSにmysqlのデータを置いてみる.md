## 試した環境
 * Amazon Linux AMI release 2012.09　64bit
 * mysql-server-5.5-1.3.amzn1.noarch

## 試した手順

 1. パッケージ更新
```
 $ sudo yum update -y
```
 1. EBSボリューム作成とマウント
  * [[EBSをEC2にマウントしてみる]]の手順で実施
 1. mysqlインストール
```
 $ sudo yum install mysql mysql-server -y
```
 1. データの移動
```
 $ sudo cp -prf /var/lib/mysql /ebs
```
 1. mysql設定
```
 $ sudo cp /etc/my.cnf{,.org}
 $ sudo vi /etc/my.cnf
 $ diff -U 0 /etc/my.cnf{.org,}
--- /etc/my.cnf.org	2012-12-11 02:05:33.411581347 +0000
+++ /etc/my.cnf	2012-12-11 02:02:58.195342814 +0000
@@ -6,2 +6,2 @@
-datadir=/var/lib/mysql
-socket=/var/lib/mysql/mysql.sock
+datadir=/ebs/mysql
+socket=/ebs/mysql/mysql.sock
@@ -13,0 +14,3 @@
+
+[client]
+socket=/ebs/mysql/mysql.sock
```
 1. mysql起動
```
 $ sudo service mysqld start
```
 1. 接続確認
```
 $ mysql
```

## 参照サイト
 * [EZ-NET： Linux の使い方: MySQL のデータベース保存先を変更する (CentOS 5.4)](http://network.station.ez-net.jp/os/linux/db/mysql/datadir/centos/5.4.asp)
 * [「Can't connect to local MySQL server through socket」エラーについて](http://www.hi-ho.ne.jp/tsumiki/book_sup2.html)