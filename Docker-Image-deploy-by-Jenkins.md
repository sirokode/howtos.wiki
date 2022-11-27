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
### Config ansible
Update /etc/ansible/ansible.cfg and /etc/ansible/hosts to point to the docker VM

Create deploy ansible playbook in /opt/docker/qa.yaml
```` sh
- hosts: qa
  become:yes
  tasks:
   - name: desc of service
     shell: docker service create --name jsrvc -p 2022:8080 mcowiti/sample3:14  
````

### Jenkins
* Identify the job to initiate the deploy job 
* Create a deploy job that activates ansible playbook, enter playbook location ( eg /opt/deploy/qa.yaml) and save
(Need to add ansible plugin to Jenkins)

