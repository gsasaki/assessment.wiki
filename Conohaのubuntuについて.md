
### アップデ―ト

$ sudo apt update

$ sudo apt dist-upgrade # "sudo apt upgrade" というのもある

$ sudo apt autoremove


### 日本語関連パッケージのインストール



日本語関連のパッケージをインストール。


$ sudo apt-get install language-pack-ja-base language-pack-ja



ロケールを日本語に変更。


$ sudo update-locale LANG=ja_JP.UTF-8 

$ source /etc/default/locale



これでエラーメッセージが日本語になりました。


### プロンプトの改造

nano .bashrc

最終行に以下を追記

export PS1="[\u@setu \W]\$ "

（ユーザー、サーバー名、カレントディレクトリー）

### アパッチのインストール

インストール
sudo apt install apache2

apachectl による制御

起動
sudo apachectl start

停止

sudo apachectl stop