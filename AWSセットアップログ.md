## EC2インスタンス
ec2-54-238-221-5.ap-northeast-1.compute.amazonaws.com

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