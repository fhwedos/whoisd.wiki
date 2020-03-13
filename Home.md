```
apt update
apt -y upgrade
mkdir -p /data/go

apt install make
apt install gcc
```

## Instalace Docker
* https://phoenixnap.com/kb/how-to-install-docker-on-ubuntu-18-04
`apt install docker.io`

## Instalace GIT
`apt install git`

## Instalace GO
* **doporučená verze Go 1.9**
* https://tecadmin.net/install-go-on-ubuntu/

**1. stažení a rozbalení Go 1.9**
```
cd /tmp
wget https://dl.google.com/go/go1.9.linux-amd64.tar.gz
tar -xvf go1.9.linux-amd64.tar.gz
mv go /usr/local
```
**2. nastavení cest a prostředí**
```
export GOROOT=/usr/local/go
export GOPATH=/data/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH
```
* výše uvedené příkazy vložit do souboru `~/.profile` nebo `~/.bashrc`, aby to zůstalo zachované i po restartu

**3. otestování**
```
go version
go env
```

## Stažení WHOISD serveru
```
cd /data/go
go get -fix github.com/fhwedos/whoisd/cmd
```