## Ansible playbook

An ansible playbook is a file( a yaml file)  with the modules of interest
Consult [ansible docs](https://docs.ansible.com) for formatting of modules

You need to be wary of the formatting!

Example copy
Defaults:
* overwrites
* backup param is no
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
Versus become
NB: become is for remote, not local(controller). If need read privileges on src file, have task that grants read to others +or
```` shell
- name: Copy file with owner and permissions
  become : yes
  ansible.builtin.copy:
    src: /srv/myfiles/foo.conf
    dest: /root/foo.conf
    owner: foo
    group: foo
    mode: '0644'
````