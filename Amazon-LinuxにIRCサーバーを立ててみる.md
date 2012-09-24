## ircd起動手順(SSLなし)
 * ec2インスタンス起動
  * Security Groupで6667番をあけておく
 * ircdサーバーインストール
```
$ sudo yum -y update
$ sudo yum install -y --enablerepo=epel ircd-hybrid
$ sudo chkconfig ircd on
$ sudo cp /etc/ircd/ircd.conf{,.org}
$ sudo vi /etc/ircd/ircd.conf
$ sudo diff -U 0 /etc/ircd/ircd.conf{.org,}
--- /etc/ircd/ircd.conf.org	2012-09-24 11:04:07.706223456 +0000
+++ /etc/ircd/ircd.conf		2012-09-24 12:13:52.996503008 +0000
@@ -56 +56 @@
-	sid = "_CHANGE_ME_";
+	sid = "1AB";
@@ -264 +264 @@
-	port = 6665 .. 6669;
+	port = 6667;
@@ -278,3 +277,0 @@
-	flags = hidden, ssl;
-	host = "192.168.0.1";
-	port = 6697;
@@ -286,5 +282,0 @@
-	host = "1.2.3.4";
-	port = 7000, 7001;
-
-	host = "3ffe:1234:a:b:c::d";
-	port = 7002;
@@ -302,0 +295 @@
+        user = "*@*";
@@ -305 +298 @@
-	password = "letmein";
+        password = "$1$cAGUeLf1$rflqkqQWtsXpAzQN4uNFm1";
@@ -1147 +1139,0 @@
-	havent_read_conf = 1;
$ sudo /etc/init.d/ircd start
```
  * sidは[0-9][A-Z0-9][A-Z0-9]のフォーマットで適当に生成
  * passwordの値は以下のコマンドで取得
```
$ /usr/libexec/ircd/mkpasswd -m
# => パスワードにしたい文字列を入力後リターン
```