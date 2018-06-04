# Deployment to production on AWS EC2 (Ubuntu 16.04)

First set up [AWS infrastructure](https://github.com/salathegroup/crowdbreaks-flask-api/wiki/AWS-infrastructure), then SSH into EC2 machine.

Instructions:
1. Create SSL keypair
```
ssh-keygen -t rsa -b 4096 -C "example@email.com"
```
2. Add public key to deploy keys in github repository and clone repo
3. Set secrets in `secrets.list`
```
cp secrets.list.example secrets.list
```
4. [Install docker and docker-compose](https://github.com/salathegroup/crowdbreaks-flask-api/wiki/Install-Docker)
5. [Install certbot, obtain certificates for `kibana.crowdbreaks.org` and `api.crowdbreaks.org` and set up automatic renewal](https://github.com/salathegroup/crowdbreaks-flask-api/wiki/Certbot-auto-renewal)
6. Run deploy script
```
source build_production.sh
```