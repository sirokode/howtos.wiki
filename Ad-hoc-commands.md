Ping with without -u set
Should fail is no usernames are set in hosts file
```` shell
ansible all -m ping
````

Below should ping prod and prompt for password for username
````shell
ansible prod -m ping -u username -k
````

Copy file to test
```` shell
ansible test -m file -a "dest=/tmp/hosts mode=755 owner=username group=groupx state=directory"
ansible test -m copy -a "src=/etc/ansible/hosts dest=/tmp/hosts"
````

Reboot
````shell
ansible test -a "/sbin/reboot"
ansible test -a "/sbin/reboot" -f -u username --become [--ask-become-pass]

````