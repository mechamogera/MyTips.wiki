## 環境
 * [AmazonLinux上にzabbixサーバーを構築してみる · mechamogera/MyTips Wiki](https://github.com/mechamogera/MyTips/wiki/AmazonLinux%E4%B8%8A%E3%81%ABzabbix%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%82%92%E6%A7%8B%E7%AF%89%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B)で構築した環境

## 手順
 1. agentを起動する前にサーバーにログインする
 1. タブ「設定」-> タブ「アクション」-> イベントソースを「自動登録」に -> 「アクションの作成」ボタン押下
 1. 以下のアクションを作成
  * 名前：適当
  * アクションの実行条件：ホスト名に含まれる"agent"
  * アクションの実行内容：ホストを追加
 1. agentを起動
 1. サーバー側でホストが追加されていることを確認

## 参照サイト
 * [第2回 運用コスト低減に有効なZabbix2.0新機能 | Think IT](http://thinkit.co.jp/story/2012/04/20/3531)