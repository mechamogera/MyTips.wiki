## 環境
 * [[AmazonLinux上にzabbixサーバーを構築してみる]]で構築した環境

## はまった
### タイプがzabbixトラッパーのアイテムを事前に用意する必要がある
 * タイプがzabbixトラッパーのアイテムを事前に用意していなくてzabbix_senderで値が送られずはまった
 * zabbix_senderでは以下のようなエラーが発生
```
$ zabbix_sender -vv -z [zabbixのホスト名/IP] -p 10051 -s [hostname] -k [キー名] -o 100
zabbix_sender [2192]: DEBUG: answer [{
	"response":"success",
	"info":"Processed 0 Failed 1 Total 1 Seconds spent 0.000108"}]
info from server: "Processed 0 Failed 1 Total 1 Seconds spent 0.000108"
sent: 1; skipped: 0; total: 1
# => successなもののFailed 1で送られてない
```
 * zabbix-serverで以下のようにしてデバッグログをはくようにしても/var/log/zabbix/zabbix_server.logで良くわからず
```
$ sudo vi /etc/zabbix_server.conf 
# => DebugLevel=5を追記
$ sudo /etc/init.d/zabbix-server restart
```

## 参考サイト
 * [1.8:manpages:zabbix_sender [Zabbix]](https://www.zabbix.com/documentation/1.8/manpages/zabbix_sender)