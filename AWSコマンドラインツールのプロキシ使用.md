## ec2-api-tools
 * 以下のような環境変数を設定することでプロキシ使用可能
```
export EC2_JVM_ARGS="-Dhttp.proxySet=true -Dhttp.proxyHost=${PXHOST} -Dhttp.proxyPort=${PXPORT} -Dhttp.proxyUser=${PXUSER} -Dhttp.proxyPass=${PXPASS} -Dhttps.proxySet=true -Dhttps.proxyHost=${PXHOST} -Dhttps.proxyPort=${PXPORT} -Dhttps.proxyUser=${PXUSER} -Dhttps.proxyPass=${PXPASS}"
```

## ec2-api-tools以外のツール
 * 基本的には以下のような設定をする。
  * ただし、プロキシ認証には対応していないようである([こちら](https://forums.aws.amazon.com/thread.jspa?messageID=361810)参照)
```
export SERVICE_JVM_ARGS=${EC2_JVM_ARGS}
```