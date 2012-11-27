##　EBSマウント

 1. EBSを作成し、EC2の/dev/sdfにアタッチする
 1. EC2でマウントする
```
$ sudo mkfs -t ext3 /dev/sdf
$ sudo mkdir /ebs
$ sudo mount /dev/sdf /ebs
```
 1. fstabに追加する
```
$ sudo vi /etc/fstab
# 以下を追加
/dev/sdf    /sdf        ext3    defaults        0   0
```

## 参照サイト
 * [Amazon EC2/EBSのマウント - EMUTYWORKS](http://emutyworks.com/?Amazon%20EC2%2FEBS%E3%81%AE%E3%83%9E%E3%82%A6%E3%83%B3%E3%83%88)
 * [Amazon EC2インスタンスにAmazon EBSストレージをマウントする ｜ クラスメソッド開発ブログ](http://dev.classmethod.jp/cloud/amazon-ec2-ebs-mount/)