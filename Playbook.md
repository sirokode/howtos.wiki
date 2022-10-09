## Ansible playbook

An ansible playbook is a file( a yaml file)  with the modules of interest
Consult [ansible docs](https://docs.ansible.com) for formatting of modules

You need to be wary of the formatting!

Example copy
```` shell
- name: sample playbook
  hosts: test
  tasks:
  - name: Copy file with owner and permissions
    copy:
    src: /srv/myfiles/foo.conf
    dest: /etc/foo.conf
    owner: foo
    group: foo
    mode: '0644'
`````

Run as:
```` shell
ansible-playbook file.yaml
````
Gotchas
* Indentation is important
* Permissions ( if need be, become)

Examples:
```` shell
- name: Copy file with owner and permissions
  copy:
    src: /srv/myfiles/foo.conf
    dest: /root/foo.conf
    owner: foo
    group: foo
    mode: '0644'
````
Versus
```` shell
- name: Copy file with owner and permissions
  become
  ansible.builtin.copy:
    src: /srv/myfiles/foo.conf
    dest: /root/foo.conf
    owner: foo
    group: foo
    mode: '0644'
````