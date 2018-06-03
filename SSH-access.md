- Download the pem files from 1Password to ~/.ssh/
- Change the permissions 
```
chmod 600 crowdbreaks.pem 
```
- Create a config file at  ~/.ssh/config
```
host crowdbreaks-stg
  Hostname ec2-35-156-108-149.eu-central-1.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/crowdbreaks-stg.pem
  ForwardX11 yes
  ForwardX11Trusted yes

host crowdbreaks-prd
  Hostname ec2-18-195-246-245.eu-central-1.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/crowdbreaks-prd.pem
  ForwardX11 yes
  ForwardX11Trusted yes
```

Connect
```
ssh crowdbreaks-prd
``` 