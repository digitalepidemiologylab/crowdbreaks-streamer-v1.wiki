(valid for Ubuntu 18.04)

## 1. Install docker
```
sudo apt install docker.io
sudo systemctl start docker
```
Make sure that docker is running `systemctl status docker`

## 2. Install docker-compose
```
sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```
Make sure everything worked: `which docker-compose`