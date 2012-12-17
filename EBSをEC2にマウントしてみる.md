##　EBSマウント

 1. EBSを作成し、EC2の/dev/sdfにアタッチする
 1. EC2でマウントする
```
$ sudo mkfs -t ext4 /dev/sdf
$ sudo mkdir /ebs
$ sudo mount /dev/sdf /ebs
```
 1. fstabに追加する
```
$ sudo vi /etc/fstab
# 以下を追加
/dev/sdf    /ebs        ext4    defaults        0   0
```

## EBS容量拡張

 1. EBSのスナップショットをとっておく 
 1. EC2からアンマウント
```
$ sudo umount /ebs
```
 1. EBSをデタッチして削除
 1. スナップショットからEBS作成(容量を増やしておく)
 1. EC2にアタッチ
 1. EC2でマウント
```
 $ sudo mount /dev/sdf /ebs
 $ df -h
# => まだ前のままの容量
```
 1. 拡張
```
 $ sudo resize2fs /dev/sdf
 $ df -h
# => 拡張された容量
```

## 参照サイト
 * [Amazon EC2/EBSのマウント - EMUTYWORKS](http://emutyworks.com/?Amazon%20EC2%2FEBS%E3%81%AE%E3%83%9E%E3%82%A6%E3%83%B3%E3%83%88)
 * [Amazon EC2インスタンスにAmazon EBSストレージをマウントする ｜ クラスメソッド開発ブログ](http://dev.classmethod.jp/cloud/amazon-ec2-ebs-mount/)
 * [Amazon EC2（AWS） EBSボリューム（HDDの容量）の変更 - サイト制作の豆知識](http://asobicocoro.com/tips/article/aws-change-ebs-volume)