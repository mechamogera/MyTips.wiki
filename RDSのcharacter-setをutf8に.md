1. 事前準備
 * [Amazon RDS Command Line Toolkit](http://aws.amazon.com/developertools/Amazon-RDS/2928)を導入して環境変数を設定しておく
```
# 以下のような感じで設定した(~/.ec2/には証明書配置済)
export EC2_PRIVATE_KEY="$(/bin/ls "$HOME"/.ec2/pk-*.pem | /usr/bin/head -1)"
export EC2_CERT="$(/bin/ls "$HOME"/.ec2/cert-*.pem | /usr/bin/head -1)"
export EC2_REGION=ap-northeast-1
```
1. DB Parameter Groupsの作成
 * Management ConsoleのRDSでCreate DB Parameter Groupを実行(以下のようなGroupを作成した)
 * Name:mysqlsetting
 * Family:mysql5.5
1. DB Parameter Groupsの確認
```
$ rds-describe-db-parameter-groups 
DBPARAMETERGROUP  default.mysql5.5  mysql5.5  Default parameter group for mysql5.5
DBPARAMETERGROUP  mysqlsetting      mysql5.5  mysql original setting
```
1. DB Parameter Groupsの設定
```
$ rds-modify-db-parameter-group mysqlsetting --parameters "name=character_set_client, value=utf8, method=immediate"
$ rds-modify-db-parameter-group mysqlsetting --parameters "name=character_set_connection, value=utf8, method=immediate"
$ rds-modify-db-parameter-group mysqlsetting --parameters "name=character_set_database, value=utf8, method=immediate"
$ rds-modify-db-parameter-group mysqlsetting --parameters "name=character_set_filesystem, value=utf8, method=immediate"
$ rds-modify-db-parameter-group mysqlsetting --parameters "name=character_set_results, value=utf8, method=immediate"
$ rds-modify-db-parameter-group mysqlsetting --parameters "name=character_set_server, value=utf8, method=immediate"
```

## 参照サイト
 * [cloudpackブログ - cloudpack（クラウドパック）Amazon EC2などクラウドの導入設計、運用・保守サービス: RDSのcharacter_set_*をutf8に変更](http://blog.cloudpack.jp/2011/03/aws-news-rds-character-set-utf8.html)