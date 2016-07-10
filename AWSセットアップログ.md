# Webサーバー
## EC2インスタンス
shiba1

## users
taishi
pochi

## @pochi

### Docker関連
```bash
## git
$ sudo yum install git

## docker
$ sudo yum install docker

## docker-compose
$ sudo su -
# curl -L https://github.com/docker/compose/releases/download/1.6.2/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
# chmod a+x /usr/local/bin/docker-compose
# exit
$ echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bashrc
$ source ~/.bashrc
```

### build
```bash
$ docker-compose build
mysql uses an image, skipping
Building web
ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket - is it running?

If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable.

$ sudo service docker start
[sudo] password for pochi: 
Starting cgconfig service:                                 [  OK  ]
Starting docker:	.                                  [  OK  ]
[pochi@ip-172-31-24-218 shiba]$ sudo chkconfig docker on
[pochi@ip-172-31-24-218 shiba]$ docker-compose build
mysql uses an image, skipping
Building web
ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket - is it running?

If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable.

$ sudo usermod -aG docker pochi

$ docker-compose build
mysql uses an image, skipping
Building web
ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket - is it running?

If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable.
```

_*一度ログアウトしてもう一度 pochi ユーザーになったらいけた*_


```bash
$ docker-compose build
mysql uses an image, skipping
Building web
Step 1 : FROM rails:onbuild
...
```

```bash
$ docker-compose up
Pulling mysql (mysql:5.6.26)...
5.6.26: Pulling from library/mysql
...
```

### nginx.conf 直す
nginx.conf 直したらいけた
https://github.com/project-pochi/Shiba/commit/9c0ef285f6ce1b283fc77d6d71c1bc4b1fee70b8


# メールサーバー
## EC2インスタンス
doberman1

## Elastic IP
doberman1に設定

## Route53
* Aレコード mail.wanpaku.dog : valueはElastic IP
* MXレコード wanpaku.dog : valueは 10 mail.wanpaku.dog.

## users
pochi

## smtpサーバーセットアップ
```bash
# sudo su pochi
$ sudo yum install postfix

We trust you have received the usual lecture from the local System
Administrator. It usually boils down to these three things:

    #1) Respect the privacy of others.
    #2) Think before you type.
    #3) With great power comes great responsibility.

[sudo] password for pochi: 
Loaded plugins: priorities, update-motd, upgrade-helper
amzn-main/latest
...
```

以下の記事に則って config ファイルの設定
http://dev.classmethod.jp/cloud/aws/mail_server_with_postfix_and_dovecot/

```bash
$ sudo vim /etc/postfix/main.cf
```

各種サービス設定

```bash
$ sudo service saslauthd start
[sudo] password for pochi: 
Starting saslauthd:
$ sudo chkconfig saslauthd on
$ sudo alternatives --config mta

There are 2 programs which provide 'mta'.

  Selection    Command
-----------------------------------------------
*+ 1           /usr/sbin/sendmail.sendmail
   2           /usr/sbin/sendmail.postfix

Enter to keep the current selection[+], or type selection number: 2

$ sudo service sendmail stop
Shutting down sm-client:                                   [  OK  ]
Shutting down sendmail:                                    [  OK  ]

$ sudo chkconfig sendmail off

$ sudo service postfix start
Starting postfix:                                          [  OK  ]

$ sudo chkconfig postfix on
```

ユーザー作成
```bash
$ sudo useradd taishi.hiraga
$ sudo passwd taishi.hiraga

$ su taishi.hiraga
$ cd
$ mkdir Maildir
```

### name serverの変更
参照: http://tech.tanaka733.net/entry/2013/09/15/%E3%81%8A%E5%90%8D%E5%89%8D.com_%E3%81%A7%E5%8F%96%E3%81%A3%E3%81%9F%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%82%92_Amazon_Route53%E3%81%A7%E7%AE%A1%E7%90%86%E3%81%97%E3%80%81%E3%82%B5%E3%83%96%E3%83%89

お名前NAVIから wanpaku.dog のname serverをawsのものに変更

_ここからが時間かかった_

次やる時は寝て待つ

### popサーバー
```bash
$ sudo su pochi
$ sudo yum install dovecot
読み込んだプラグイン:priorities, update-motd, upgrade-helper
依存性の解決をしています
--> トランザクションの確認を実行しています。
---> パッケージ dovecot.x86_64 1:2.2.10-5.17.amzn1 を インストール
--> 依存性解決を終了しました。
...
```

configファイルの設定

http://dev.classmethod.jp/cloud/aws/mail_server_with_postfix_and_dovecot/

### サービスの起動
```bash
$ sudo service dovecot start
Starting Dovecot Imap:                                     [  OK  ]

$ sudo chkconfig dovecot on
```

### Gmail 設定
smtpサーバーとpopサーバーそれぞれを登録
途中エラーコードに合わせてpopサーバーの設定いじった

### ユーザー追加
上記と同様にメンバー分のユーザーを作ってホームディレクトリに受信箱設置