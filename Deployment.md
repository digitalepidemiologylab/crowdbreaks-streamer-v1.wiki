# Deployment to production on AWS EC2 (Ubuntu 18.04)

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

## Redis warnings
Redis will issue two warnings on start-up when run on a EC2 machine. Both are config settings to be made on the host machine. After having made those settings Redis needs to be restarted.
```bash
# Fix "WARNING overcommit_memory is set to 0! Background save may fail under low memory condition."
sudo sysctl vm.overcommit_memory=1
# Fix "WARNING you have Transparent Huge Pages (THP) support enabled in your kernel. This will create latency and memory usage issues with Redis"
sudo sh -c "echo never > /sys/kernel/mm/transparent_hugepage/enabled"
sudo sh -c "echo never > /sys/kernel/mm/transparent_hugepage/defrag"
```
