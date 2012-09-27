 * 以下のような感じでプラットフォームごとに処理を変えられるらしい
  * [Recipes - Chef - Opscode Open Source Wiki](http://wiki.opscode.com/display/chef/Recipes#)参照

 * プラットフォーム別に処理
  * node[:platform_version]でバージョンも取れる
```
case node[:platform]
when "ubuntu"
when "centos", "redhat", "amazon"
end
```
 * メソッドで判定もできる
```
if platform?("ubuntu")
end
```