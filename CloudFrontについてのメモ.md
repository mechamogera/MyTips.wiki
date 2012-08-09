## methodについて
 * CloudFrontではGet、Headメソッドのみのサポートとなる(Postがサポート予定)
  * PostやPutなどは403エラーが返る
 
 * 参照
  * [AWS Developer Forums: CloudFront Form Submit Error 403 ...](https://forums.aws.amazon.com/thread.jspa?threadID=99549)
  * [Amazon CloudFront FAQs | アマゾン ウェブ サービス（AWS 日本語）](http://aws.amazon.com/jp/cloudfront/faqs/#What_types_of_HTTP_requests_are_supported_by_Amazon_CloudFront)

## multi-originを試してみる
 1. GET /testで適当な内容を返すEC2を作成
 1. 作成したEC2をELBから利用できるように設定
 1. s3にバケットを作って適当なファイルを配置
 1. CloudFrontを作成
  * 作成したs3バケットをoriginに設定する
 1. CloudFrontを編集
  1. Distribution SettingのOriginに作成したELBを追加
  1. Distribution SettingのBehaviorsにOrigin：ELB、Path Pattern：/testのBehaviorを追加
 1. CloudFrontにGET /testしてみる => OK
 1. CloudFrontにS3のファイルをGETしてみる => OK