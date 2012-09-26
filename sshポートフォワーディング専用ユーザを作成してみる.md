## 確認環境
 * Amazon Linuxでec2-userで作業

## ユーザ(hoge)作成手順
 1. ユーザ作成
```
$ sudo useradd hoge
```
 1. ssh用の鍵作成
```
$ sudo su - hoge
$ ssh-keygen -t rsa
# => デフォルトで設定
$ cat .ssh/id_rsa.pub >> .ssh/authorized_keys
$ chmod 600 .ssh/authorized_keys
$ exit
$ sudo cp /home/hoge/.ssh/id_rsa .
$ sudo chown ec2-user.ec2-user id_rsa
```
 1. rbash準備
```
$ sudo ln -s /bin/bash /bin/rbash
$ sudo vi /etc/shells
# => /bin/rbashを追加
```
 1. ユーザにrbash設定
```
$ sudo chsh -s /bin/rbash hoge
$ sudo su - hoge
$ rm .bash*
$ exit
$ echo 'export PATH=$HOME/bin' | sudo tee /home/hoge/.bash_profile
$ sudo chown root.root /home/hoge/.bash_profile
$ sudo chmod 644 /home/hoge/.bash_profile
```
 1. ssh用の鍵をとってきてhogeユーザでアクセス => OK
  * ほとんど何もできない
 1. hogeユーザでポートフォワーディング => OK

## 参照サイト
 * [SSH ポートフォワード専用のユーザーを作成する](http://blog.recyclebin.jp/archives/555)
 * [＠IT：特定のコマンドしか実行できないユーザーIDを作成するには](http://www.atmarkit.co.jp/flinux/rensai/linuxtips/363rbashuser.html)