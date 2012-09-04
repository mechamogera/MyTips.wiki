## 取得方法
 * EC2インスタンス上で以下を実行する
```
$ curl http://169.254.169.254/latest/meta-data/iam/security-credentials/[EC2に設定したIAM Role名]
{
  "Code" : "Success",
  "LastUpdated" : "2012-09-04T07:57:56Z",
  "Type" : "AWS-HMAC",
  "AccessKeyId" : "XXXX",
  "SecretAccessKey" : "XXXX",
  "Token" : "XXXX",
  "Expiration" : "2012-09-04T14:09:05Z"
}
```

## 参考サイト
 * [AWS Identity and Access Management - Amazon Elastic Compute Cloud](http://docs.amazonwebservices.com/AWSEC2/latest/UserGuide/UsingIAM.html#UsingIAMrolesWithAmazonEC2Instances)