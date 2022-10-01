Ansible 

## Install

sudo apt-get update​;
sudo apt-get install software-properties-common;
sudo apt-add-repository --yes --update ppa:ansible/ansible;
sudo apt-get install ansible


## Check version
ansible --version

## Configure hosts and config
Located at /etc/ansible/

### ansible config
If do not want ti use ssh:

[default]
host_key_checking = false

###Hosts file

[test]
IP ansible_ssh_user=worker ansible_ssh_pass=Password1



