# Setup Tutorial

## Download Tools
### VirtualBox
https://www.virtualbox.org/wiki/Downloads

please install version >= 5.x

### Homebrew
http://brew.sh/index_ja.html

```bash
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Docker Tools
#### Docker
```bash
$ brew install docker
```

#### Docker Machine
```bash
$ brew install docker-machine
```

#### Docker Compose
```bash
$ brew install docker-compose
```

## Download Application
```bash
$ cd ~/path/to/workspace
$ git clone git@github.com:project-pochi/Shiba.git shiba
$ cd shiba
```

## Setup Docker Machine
```bash
$ docker-machine create --driver virtualbox dev
...

$ docker-machine ls
NAME   ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER    ERRORS
dev    -        virtualbox   Running   tcp://192.168.99.100:2376           v1.10.0
```

```bash
$ eval "$(docker-machine env dev)"

$ echo 'eval "$(docker-machine env dev)"' >> ~/.bashrc
```

```bash
$ docker-machine start dev
...

$ docker-machine ip dev
192.168.99.100
```

## Setup Application
### Build Docker Images and Start Containers
```bash
# @~/path/to/workspace/shiba
$ docker-compose build
...

$ docker-compose up
...
```
please open another tab

### Setup DB
```bash
$ docker-compose run web rake db:create
$ docker-compose run web rake db:migrate
```

## Access Application
```bash
$ docker-machine ip dev
192.168.99.100
```
access to `192.168.99.100:3000`