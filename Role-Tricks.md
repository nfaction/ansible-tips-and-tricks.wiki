## Runnning playbooks in role and in ansible root

This allows the playbook to reside inside the `role/<role-name>` directory. In this example, we are using the `rename-instance` role to do this.

First need a `set_fact` to remap `{{ playbook_dir }}`:

```
  pre_tasks:

    # Workaround to run playbook inside this role (not needed in run in nova-deploy/<playbook>.yaml)
    - name: set playbook dir when running this playbook here
      set_fact:
        ansible_root_dir: "{{ playbook_dir | regex_replace('/roles/rename-instance', '') }}"
        ssh_port_probe_path: "{{ playbook_dir }}/../../roles/ssh-port-probe/tasks/main.yaml"
      when: "'/roles/rename-instance' in playbook_dir"
```

Make some defaults to override by default in `defaults/main.yml`:

```
# Workarounds for running the playbook in this role
ansible_root_dir: "{{ playbook_dir }}"
ansible_root_dir_roles_path: "{{ ansible_root_dir }}/roles"
```

After the `ansible_root_dir` has been set to take place of `{{ playbook_dir }}`, swap out all paths for `{{ ansible_root_dir }}` instead.

If there is an `include:` statement, default it to the root of the role's `tasks/*.yaml` directory. E.g.

```
- include: "{{ ssh_port_probe_path | default('../../ssh-port-probe/tasks/main.yaml') }}"
  when: swap_hosts | bool and rename_instance | bool
  tags: update-host-info
```