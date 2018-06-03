# Deployment to production on AWS EC2 (Ubuntu 16.04)

A few things to note:
* Needs at least a t2.small instance to work properly, however should also work on a micro
* For this installation to work make sure ports 80 and 433 are open to public in the AWS security group attached to the EC2, and the respective domains for Elasticserach and the API are registered on the DNS provider and are pointing to the correct IP on EC2.

Instructions
1. Create SSL keypair
```
ssh-keygen -t rsa -b 4096 -C "example@email.com"
```
2. Add public key to deploy keys in github repository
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