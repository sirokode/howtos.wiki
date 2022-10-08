Ping with without -u set
Should fail is no usernames are set in hosts file
```` shell
ansible all -m ping
````

Below should ping prod and prompt for password for username
````shell
ansible prod -m ping -u username -k
````

Create a user(very simple, may not create user home)
To do this, python v3.6+ must be installed both on your Ansible controller host and the remote node machine

```` shell
ansible test -m ansible.builtin.user -a "name=apollo1 uid=1004 group=groupx"
````
Create a file, check if created
```` shell
ansible all -a "touch /tmp/remotefile"
ansible all -a "ls -l /tmp/"
````

Check status
```` shell
ansible all -a "free -m"
ansible all -a "df -h"
ansible all -a "uptime"
````

Copy file to test
```` shell
ansible test -m file -a "dest=/tmp/hosts mode=755 owner=username group=groupx state=directory"
ansible test -m copy -a "src=/etc/ansible/hosts dest=/tmp/hosts"
````

Reboot
````shell
ansible test -a "/sbin/reboot"
ansible test -a "/sbin/reboot" -u username --become
ansible test -a "/sbin/reboot" -f 10 -u username --become

````
In the above can have optional become password
```` shell
ansible test -a "/sbin/reboot" -f -u username --become --ask-become-pass
````
