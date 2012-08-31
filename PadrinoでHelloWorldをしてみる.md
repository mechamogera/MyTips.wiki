PadrinoでHelloWorldなプロジェクトを作成してみる

## 実行環境
 * ruby 1.9.3p194 (2012-04-20 revision 35410) [i686-linux]
 * padrino (0.10.7)

## 作成手順

 1. 前準備
```
gem install padrino
```
 1. プロジェクト作成
```
padrino project g hoge
```
 1. bundle install
```
cd hoge
bundle install
```
 1. lib作成
```
mkdir lib
vi lib/moge.rb
# => 以下の内容にする
class Moge
  def self.hello
    "hello world"                                                                                                                                  
  end 
end
```
 1. コントローラ作成
```
bundle exec padrino g controller hoge
vi app/controllers/hoge.rb
# => 以下の内容に変更
Hoge.controllers :hoge do                                                                                                                          
  get 'hello' do
    Moge.hello
  end 
end
```
 1. サーバー起動とアクセス
```
bundle exec padrino s
```
  * => [http://localhost:3000/hoge/hello](http://localhost:3000/hoge/hello)にアクセス