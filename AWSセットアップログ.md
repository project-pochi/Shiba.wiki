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
Aレコード mail.wanpaku.dog : valueはElastic IP
MXレコード wanpaku.dog : valueは 10 mail.wanpaku.dog.

## users
pochi
