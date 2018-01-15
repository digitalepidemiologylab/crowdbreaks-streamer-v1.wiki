# Install guide for Ubuntu 16.04

## 1. Install docker
```
cd && mkdir downloads && cd downloads
curl -fsSL get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```
Make sure that docker is running `systemctl status docker`

## 2. Install docker-compose
```
sudo curl -L https://github.com/docker/compose/releases/download/1.18.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```
Make sure everything worked: `which docker-compose`