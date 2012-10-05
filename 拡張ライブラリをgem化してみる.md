 * メモ
```
 $ bundle gem hello
 $ mkdir hello/ext
 $ git clone git://gist.github.com/3838813.git
 $ cp 3838813/* hello/ext
 $ cd hello
 $ git add ext
 $ vi hello.gemspec
#  s.extensions = ["ext/extconf.rb"]
#  s.require_paths = ["ext", "lib"]
 $ rake build
 $ gem install pkg/hello*
```