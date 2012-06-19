## 利用しているプラグイン
### [Plot plugin](http://wiki.jenkins-ci.org/display/JENKINS/Plot+Plugin)

### [Jenkins SSH plugin](http://wiki.jenkins-ci.org/display/JENKINS/SSH+plugin)
 * リモートホストでシェルを実行できる。
 * 環境変数が扱えない、ログに標準エラー出力の内容が出力されないという不満点があったため[改造](https://github.com/mechamogera/ssh-plugin)して利用している。
 * 使用例：jenkinsのスレーブやjavaを入れたくないサーバーに対して処理を実行したい場合に使用している。

### [Throttle Concurrent Builds Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Throttle+Concurrent+Builds+Plugin)

### [Jenkins IRC Plugin](http://wiki.jenkins-ci.org/display/JENKINS/IRC+Plugin)
 * IRCにビルド結果を通知することができる。

### [Mask Passwords Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Mask+Passwords+Plugin)
 * マスキングされた環境変数を使用できる(jenkinsのコンソールログでも環境変数はマスキングされる)。
 * 使用例：暗号化zipを解凍するジョブの実行でパスワードが第三者に見られないようにするために利用している。

### [Parameterized Trigger Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Parameterized+Trigger+Plugin)

### [Jenkins Xvfb plugin](http://wiki.jenkins-ci.org/display/JENKINS/Xvfb+Plugin)
 * ジョブ実行中にXフレームバッファのXvfbが利用できる。
 * 使用例：jenkinsジョブからGUIを伴うプログラム(cucumber、capybaraを用いたfirefoxの自動テストなど)を実行したいような場合に用いている。

### [Rvm](https://wiki.jenkins-ci.org/display/JENKINS/RVM+Plugin)
 * rubyのバージョンとgemの切り替えを可能にする[rvm](https://rvm.io/)でジョブ実行時に使用するrubyのバージョンとgemセットを指定できる。
 * 個人のユーザー環境にインストールしたrvmは利用できるが、/usr/local環境のようなユーザ間で共通な環境にインストールしたrvmでは利用できないようである。