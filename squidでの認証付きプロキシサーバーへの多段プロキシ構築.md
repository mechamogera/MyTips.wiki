 * ローカルネットワークで認証がいるプロキシサーバーに対して多段プロキシサーバーを立ててみる

## 実験環境
 * centos 6.3
 * squid 3.1.10-9

## 構築手順
 1. squidインストール
 1. /etc/squid/squid.conf設定
```
$ sudo diff -U 0 /etc/squid/squid.conf{.default,}
--- /etc/squid/squid.conf.default	2012-09-19 19:36:53.000000000 +0900
+++ /etc/squid/squid.conf	2012-10-15 12:46:47.864808430 +0900
@@ -50,0 +51,2 @@
+cache_peer [proxyサーバーホスト名] parent [proxyサーバーポート番号] 0 login=[ユーザ名]:[パスワード]
+http_access allow all
@@ -65 +67 @@
-hierarchy_stoplist cgi-bin ?
+# hierarchy_stoplist cgi-bin ?
```
 1. squid起動
 1. 確認
  * => firefoxでプロキシサーバーにlocalhost:3128を指定してアクセス：とりあえずfirefoxからのgoogle検索くらいはOK

## 参照サイト
 * [Pro Memoria: Squidインストール](http://m-okita.blogspot.jp/2007/04/squid.html)