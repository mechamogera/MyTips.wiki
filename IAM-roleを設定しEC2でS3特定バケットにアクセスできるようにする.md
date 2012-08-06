## IAM roleの設定
1. ManagementConsoleのIAMからRolesを表示し、Create New Roleをする
1. 作成したroleに以下のようなPermissionsを設定する
```
{
  "Statement": [
    {
      "Action": [
        "s3:*"
      ],
      "Effect": "Allow",
      "Resource": [
        "arn:aws:s3:::[バケット名]/*"
      ]
    },
    {
      "Action": [
        "s3:*"
      ],
      "Effect": "Allow",
      "Resource": [
        "arn:aws:s3:::[バケット名]"
      ]
    }
  ]
}
```
1. ec2を作成する際にIAM Roleに上記で作成したroleを割り当てる
 * => access key、secretなしでS3にアクセスできるようになる

## 補足
 * ec2でroleを割り当てるためには以下の権限が必要
  * iam:PassRole
  * Source：arn:aws:iam::[AWS アカウント IDの12桁の数字]:role/[role名]

## 参照サイト
* [IAM roles for EC2 instancesを使ってみる ｜ Classmethod.dev()](http://dev.classmethod.jp/cloud/iam-roles-for-ec2-instances/)