Deploy an image pushed to docker hub via jenkins by use of ansible

## Prerequisites
* The jenkins VM needs to have ansible
* The docker controller node needs to have ansible user 

user can be installed via:
```` sh
wget https://raw.githubusercontent.com/sirokode/classdemos/main/user.sh
chmod +x user.sh
./user.sh
````
Create deploy
Author ansible playbook in /opt/docker/qa.yaml
```` sh
- hosts:ga
  become:yes
````
