Anyone can write Ansible, but there are a few things that can be done to vastly improve and simplify how Playbooks and Roles are written.

For starters, writing the bulk of your code inside a Role instead of a Playbook gives you the ability to easily re-use your code elsewhere in other Playbooks, as well as present sensible defaults to variables inside your code.

```
ntp/
├── defaults
│   └── main.yml
├── tasks
│   └── main.yml
├── templates
│   ├── CentOS.ntp.conf.j2
│   ├── Ubuntu.ntp.conf.j2
│   └── ntp.conf.j2
└── vars
    ├── CentOS.yml
    └── Ubuntu.yml
```