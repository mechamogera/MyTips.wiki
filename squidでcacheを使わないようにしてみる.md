 * squidでcacheしないようにしてみる

## 実験環境
 * OS：Amazon Linux 64bit
 * squid：3.1.10-1

## 実験手順
 1. squid.confに以下の設定を追加する
```
no_cache deny all
```
 1. squidリスタート
```
$ sudo /etc/init.d/squid restart
```
 1. 確認
  * [診断くん](http://taruo.net/e/)に接続([診断くんヘルプ](http://www.na.sakura.ne.jp/~takami/envhelp.html))
   * => OK：HTTP_CACHE_CONTROLで必ずmax-age=0となる
  * レスポンスのX-Cacheヘッダを確認
   * => OK：MISS from [サーバー名]となる

## 参照サイト
 * [squid : Optimising Web Delivery](http://www.squid-cache.org/Doc/config/)
 * [suz-lab - blog: Squidでキャッシュしない設定](http://blog.suz-lab.com/2008/09/squid.html)