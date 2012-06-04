# sporkを利用してみる
## sporkの導入
1. spork、spork-testunitをGemfileに追加
 * [追加例](https://github.com/mechamogera/MyTips/commit/15582a7cd49cd1bce1a69b1c1d14018eab91baf8#diff-0)
1. gemインストール
```
bundle install
```
1. spork設定追加
``` 
bundle exec spork --bootstrap
```
 * test_helper.rbに[spork用の設定](https://github.com/mechamogera/MyTips/commit/15582a7cd49cd1bce1a69b1c1d14018eab91baf8#diff-5)が追加

## sporkの利用
 1. spork起動
  * 1つのコンソールでRAILS_ROOTに移動
```
spork
```
 1. テストの実行
  * 他のコンソールでRAILS_ROOTに移動
```
testdrb [テスト対象のファイル]
```
  * 例：`testdrb test/functional/*/*.rb`

## 速度の比較
 * テスト対象コード：[sample_blog](https://github.com/mechamogera/MyTips/zipball/for_spork)
 * 通常のテスト実行による時間計測
```
$ time ruby test/functional/reports_controller_test.rb
Loaded suite test/functional/reports_controller_test
Started
...............
Finished in 0.527000 seconds.

15 tests, 29 assertions, 0 failures, 0 errors, 0 skips

Test run options: --seed 23823

real	0m5.665s
user	0m5.216s
sys	0m0.405s
```
 * sporkによる時間計測
```
$ time testdrb test/functional/reports_controller_test.rb 
Loaded suite reports_controller_test
Started
...............
Finished in 0.531248 seconds.

15 tests, 29 assertions, 0 failures, 0 errors, 0 skips

Test run options: --seed 48319

real	0m1.507s
user	0m0.088s
sys	0m0.028s
```

## 参照
 * [Spork-testunit - speed up testing of Rails #Ruby - Qiita](http://qiita.com/items/1556)
 * [Spork+Guardによる高速自動テスト - 祈れ、そして働け ～ Ora et labora](http://d.hatena.ne.jp/tetsuyai/20110916/1316192949)