Ansible 

## Install on ubuntu 22.04

```` shell
sudo apt-get update​
sudo apt-get install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt-get install ansible
````


## Check version
ansible --version

## Configure hosts and config files
Located at /etc/ansible/

### ansible config
If do not want to use ssh keys:

```` shell
[defaults]

host_key_checking = false
````

###Hosts file

Obey the structure of the file
```` shell
[test]
IP ansible_ssh_user=worker ansible_ssh_pass=Password1
````



