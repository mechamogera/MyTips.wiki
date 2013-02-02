## 試した環境
 * Amazon Linux AMI 2012.09

## 手順
 1. 前準備
```
$ sudo yum update -y
$ sudo yum install -y gcc-c++ patch readline readline-devel zlib zlib-devel libyaml-devel libffi-devel openssl-devel make bzip2 autoconf automake libtool bison git
```
 1. rbenvインストール
```
$ cd /usr/local
$ sudo git clone git://github.com/sstephenson/rbenv.git rbenv
$ sudo mkdir /usr/local/rbenv/shims /usr/local/rbenv/versions

$ echo 'export RBENV_ROOT=/usr/local/rbenv' >> ~/.bash_profile
$ echo 'export PATH=$RBENV_ROOT/bin:$PATH' >> ~/.bash_profile
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
$ source ~/.bash_profile

$ sudo visudo
# => RBENV_ROOTをenv_keepに追加
Defaults    env_keep += "RBENV_ROOT"
# => secure_pathに/usr/local/rbenv/bin追加
Defaults    secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/usr/local/rbenv/bin
```
 1. ruby-buildインストール
```
$ sudo mkdir /usr/local/rbenv/plugins
$ cd /usr/local/rbenv/plugins
$ git clone git://github.com/sstephenson/ruby-build.git
```
 1. rubyインストール
```
$ rbenv install -l
# => インストール可能なバージョン確認
$ sudo rbenv install 1.9.3-p374
$ sudo rbenv global 1.9.3-p374
$ ruby -v
```