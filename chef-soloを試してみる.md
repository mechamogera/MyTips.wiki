 * awsのec2でchef soloを試してみる

## User Dataとchef soloを試してみる
 * インスタンス作成時にUser Dataに以下を指定
```
#!/bin/bash
yum update -y
yum install -y git gcc-c++ patch readline readline-devel zlib zlib-devel libyaml-devel libffi-devel openssl-devel make bzip2 autoconf automake libtool bison iconv-devel
curl -L https://get.rvm.io | bash -s stable
source /etc/profile.d/rvm.sh
rvm install 1.9.3
rvm use 1.9.3
gem install chef --no-rdoc --no-ri
cp /usr/share/zoneinfo/Japan  /etc/localtime
git clone https://github.com/mechamogera/MyTips.git /tmp/MyTips
chef-solo -c /tmp/MyTips/chef-test/chef-repo/.chef/solo.rb -j /tmp/MyTips/chef-test/chef-repo/.chef/chef.json
```

### はまった
 * cloud-configでやろうと思っていたが''を付ける付けないがよくわからなかったのでやめた
 * microインスタンスだとsshログインできるようになった時点ではまだ処理は完了しておらず処理完了を待つ必要がある

## レシピ作成手順
 * [Chef Repository - Chef - Opscode Open Source Wiki](http://wiki.opscode.com/display/chef/Chef+Repository)参照
```
git clone git://github.com/opscode/chef-repo.git
cd chef-repo
knife cookbook create hoge -o cookbooks
```
 * [こんな感じ](https://github.com/mechamogera/MyTips/tree/master/chef-test/chef-repo/cookbooks)でレシピ作った

## 参考サイト
 * [Resources - Chef - Opscode Open Source Wiki](http://wiki.opscode.com/display/chef/Resources)
 * [Rubyist Magazine - Chef でサーバ管理を楽チンにしよう！ (第 1 回)](http://jp.rubyist.net/magazine/?0035-ChefInDECOLOG)
 * [Rubyist Magazine - Chef でサーバ管理を楽チンにしよう！ (第 2 回)](http://jp.rubyist.net/magazine/?0037-ChefInDECOLOG)
 * [chef-soloで作業環境構築の自動化 | ひげろぐ](http://higelog.brassworks.jp/?p=654)