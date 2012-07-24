
## EC2インスタンスをさわってみる
 * 以下を参照してAWS Management ConsoleでEC2インスタンスをさわってみた。
  * [はじめてのアマゾンクラウド②[仮想サーバ(Amazon EC2)を立ち上げる]](http://www.slideshare.net/kentamagawa/3amazon-ec2)

### Security Groupについて
 * ポート番号(範囲)とSource(アクセス元)を指定してSecrurity GroupでEC2インスタンスへのアクセスを制限できる
 * SourceはIPアドレス(範囲)と他のSecurity Group
 * 1インスタンスには複数のSecurity Groupが指定可能
  * [Security Groups - Amazon Elastic Compute Cloud](http://docs.amazonwebservices.com/AWSEC2/latest/UserGuide/using-network-security.html#concepts-security)参照

## S3をさわってみる
 * 以下を参照してS3をさわってみた。
  * [はじめてのアマゾンクラウド③『S3にwebコンテンツを保存』](http://www.slideshare.net/kentamagawa/s3web)

## aws-sdk gemでさわってみる

## ec2-api-toolsを使ってみる
 * コマンドラインからインスタンス作ったりEBS操作できたりする
 
 1. OSXのbrewでec2-api-toolsインストール(javaはインストール済)
 

## s3にコマンドラインでアクセスしてみる