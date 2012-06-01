# sporkを利用してみる
## sporkの導入
1. spork、spork-testunitをGemfileに追加
 * [追加例](https://github.com/mechamogera/MyTips/commit/15582a7cd49cd1bce1a69b1c1d14018eab91baf8#diff-0)
1. gemインストール
 * `bundle install`
1. spork設定追加 
 * `bundle exec spork --bootstrap`
  * test_helper.rbに[spork用の設定](https://github.com/mechamogera/MyTips/commit/15582a7cd49cd1bce1a69b1c1d14018eab91baf8#diff-5)が追加

## sporkの利用
 1. spork起動
  * 1つのコンソールでRAILS_ROOTに移動
  * `spork`
 1. テストの実行
  * 他のコンソールでRAILS_ROOTに移動
  * `testdrb [テスト対象のファイル]`
  * 例：`testdrb test/functional/*/*.rb`

## 参照
 * [Spork+Guardによる高速自動テスト - 祈れ、そして働け ～ Ora et labora](http://d.hatena.ne.jp/tetsuyai/20110916/1316192949)