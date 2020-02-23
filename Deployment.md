# Deployment to production on AWS EC2 (Ubuntu 16.04)

1. Update system
```
sudo apt update && sudo apt upgrade
```
2. Create SSL keypair
```
ssh-keygen -t rsa -b 4096 -C "example@email.com"
```
3. Add public key to deploy keys in github repository and clone repo
4. Set secrets in `secrets.list`
```
cp secrets.list.example secrets.list
```
5. [Install docker and docker-compose](https://github.com/salathegroup/crowdbreaks-flask-api/wiki/Install-Docker)
6. [Install certbot, obtain certificates for `kibana.crowdbreaks.org` and `api.crowdbreaks.org` and set up automatic renewal](https://github.com/salathegroup/crowdbreaks-flask-api/wiki/Certbot-auto-renewal)
6. Run deploy script
```
source build_production.sh
```