h2. 導入環境
 * osx 10.6.8
 * Homebrew 0.9.2
 * git-flow 0.4.1
 * proxy
  * http proxy、https proxy有
  * gitプロトコル不可

h3. 手順
 * HTTP_PROXY、HTTPS_PROXYあたりの環境変数設定済
```
$ brew install git-flow
# => git://github.com/nvie/shFlags.gitでダウンロードしようとして失敗
$ cd /Library/Caches/Homebrew/git-flow--git
$ git clone https://github.com/nvie/shFlags.git
$ brew install git-flow
```