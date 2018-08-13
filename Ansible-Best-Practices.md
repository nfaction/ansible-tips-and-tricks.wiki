Anyone can write Ansible, but there are a few things that can be done to vastly improve and simplify how Playbooks and Roles are written.

For starters, writing the bulk of your code inside a Role instead of a Playbook gives you the ability to easily re-use your code elsewhere in other Playbooks, as well as present sensible defaults to variables inside your code.

## How to write Ansible within your Role

There is a general flow to writing roles that will allow you to leverage the ability to support multiple OSes as well as one or more at a given time with the same base code.

### Structure of a Role

Instead of writing a `deploy-blah-centos.yml` and `deploy-blah-ubuntu.yml`, you can include OS major and minor changes within a single set of tasks, which will allow you to easily support newer OSes and other distributions easily.

As an example, consider the example for the `ntp` role below, which can also be found in this repository. As you can see, the bulk of the operational code sits inside `tasks/main.yml`, sensible default variables for ALL possible options can be found in `defaults/main,yml`. To specify differences in variables or configuration files, you can make them specifically for a particular OS major or minor version in `vars/<distribution>.yml` or `templates/<distribution>.<file>.j2` respectively. This can of course be broken down further, but at a top-level, this will give you the basics you need to build better Ansible.

``` bash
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

### Task ordering to simplify upgrading/building Ansible

It can be difficult to know where to start and how to structure your code to begin with. It can be tempting to put the bulk of your code in a Playbook and have core tasks inside of a Role, however this is dangerous because it makes it extremely difficult to share that Role or re-use it elsewhere. All of the modules listed below can be found in the [Ansible Documentation](https://docs.ansible.com/ansible/latest/modules/modules_by_category.html).

Here are some basic rules or things to consider while building your role. All steps below will be placed inside `<role-name>/tasks/main.yml`.

1. Gather facts, pull in any variables you need to perform the tasks in this role. Just remember that all variables in `defaults/main.yml` are already loaded, but can be overriden by literally anything else that is included. Anything that is common across all your environments should be placed in `defaults/main.yml`

    ``` yaml
    - include_vars: <variable-file>.yml

    OR
    
    - include_vars: "{{ item }}"
      with_first_found:
        - "{{ ansible_distribution }}-{{ ansible_distribution_major_version}}.yml"
        - "{{ ansible_distribution }}.yml"
    ```

2. Install dependencies, packages and other tools that are critical to the rest of the role.

    ``` yaml
    # Let Ansible variables figure out the package manager (Supported by most versions of Ansible)
    - action: >
        {{ ansible_pkg_mgr }} name={{ item }} state=present update_cache=yes
      with_items:
        - package1
        - package2

    OR
    
    # Ansible 2.0+ only, Ansible figures out which package manager to use
    - package
        name: "{{ item }}"
        state: present
        update_cache: yes
      with_items:
        - package1
        - package2
    OR
    
    # Install pip packages (easy_install is a pre-req to using pip module if pip is not already installed)
    - easy_install:
        name: pip

    - pip:
        name: "{{ item }}"
        state: present
      with_items:
        - pip-package1
        - pip-package2
    
    # The following are NOT recommended unless you are using options specific to a certain package manager
    - yum:
        name: "{{ item }}"
        state: present
        update_cache: yes
      with_items:
        - package1
        - package2
      when: ansible_os_family == "RedHat"
    
    OR
    
    - apt:
        name: "{{ item }}"
        state: present
        update_cache: yes
      with_items:
        - package1
        - package2
      when: ansible_os_family == "Debian"
    ```

1. Copy, template and populate files, configuration files, credentials and other items required to configure a service or software installation

    ``` yaml
    # Template a configuration file that needs variables populated as part of copy. 
    # Automatically pathed to "<role-name>/templates/"
    - template:
        src: "{{ item }}"
        dest: /path/to/config/file
      with_first_found:
        - "{{ ansible_distribution }}-{{ ansible_distribution_major_version }}.<config-file>.conf.j2"
        - "{{ ansible_distribution }}.<config-file>.conf.j2"
        - "<config-file>.conf.j2"
    
    OR
    
    # Copy files to host (Does not allow changes in-flight, use template module instead)
    # Automatically pathed to "<role-name>/files/"
    - copy:
        src: "{{ item }}"
        dest: /path/to/config/file
      with_first_found:
        - "{{ ansible_distribution }}-{{ ansible_distribution_major_version }}.<config-file>.conf.j2"
        - "{{ ansible_distribution }}.<config-file>.conf.j2"
        - "<config-file>.conf.j2"

    # NOTE: Sometimes you may want to perform tasks/copy files depending on a OS type.
    # Using "when:" clauses can help.
    # E.g. do some task based on SystemD
    - <some-module>
        option: blah
      when: ansible_service_mgr == "systemd"
    ```

1. Start or Enable Services


    ``` yaml
    # Start and enable service(s) on boot. Service module automatically redirects to SystemD, 
    # and is safe to use.
    - service:
        name: "{{ item }}"
        state: started
        enabled: yes
      with_items:
        - service1
        - service2
    
    # Ansible 2.2+ Use SystemD directly, to leverage more options specific to SystemD.
    - systemd:
        name: "{{ item }}"
        state: started
        enabled: yes
        daemon_reload: yes
      with_items:
        - service1
        - service2

    #  Ansible 2.2+ Use SystemD's daemon-reload to source your custom systemd file
    - systemd:
        name: <my-custom-systemd-template>
        state: started
        enabled: yes
        daemon_reload: yes
    ```

1. Perform any cleanup, or tests

    ``` yaml
    # Remove any files that aren't needed anymore
    - file:
        path: "{{ item }}"
        state: absent
      with_items:
        - /path/to/remote/file/to/remove1
        - /path/to/remote/file/to/remove2

    OR
    
    # Run any test Bash or Python script to verify functionality of Software/Service. 
    # Scripts are automatically pathed to "<role-name>/files/", unless you provide a full path elsewhere.
    - script: <my-script-to-run-on-remote-host>.sh
    
    OR
    
    # Run any final manual shell commands
    - shell: "{{ item }}"
      with_items:
        - "shell-command1"
        - "shell-command2"
    ```

Generally speaking, by using this work-flow, this will handle 90%+ of all deployment use-cases out there. It not only helps you to keep organized, but also forces you to not over-complicate your role. You might also notice that as you tackle more complex problems, that this method helps you more easily break up a large role into other smaller roles.

For more advanced cases, it can be very useful to break up a role into one or more parts, such as a `prestage` and `deploy` so that you can speed up the time of a deploy in production by prepping hosts ahead of time.

As a final note, ALWAYS write your Ansible to be idempotent. This is critical to re-using Ansible and allowing roles to be used and re-ran multiple times without issue. Unlike most configuration management systems, Ansible does not have an agent to do it's bidding. Ansible CAN be used to ensure a state by re-running over and over, but something like Ansible Tower or some other Ansible runner is required to make that happen.

For a definition of the terms used above, see the [Ansible Glossary](https://docs.ansible.com/ansible/latest/reference_appendices/glossary.html) as well as some basic concepts layed out in the documentation [here.](https://docs.ansible.com/ansible/2.6/user_guide/playbooks_intro.html#tasks-list)
   
### Using variables to handle differences of environments

Another very important part to building versitile and future-proof Ansible is to variable-ize as much as possible to allow for maximum functionality through overrides of OS differences. 

What does this mean?

Anything you write in Ansible, and I mean literally **ANYTHING**, if it can or will ever change, MAKE IT A **VARIABLE!** It may feel silly to variable-ize something that seems so static, but there will inevitably come a time or a host that does not use that hard-coded value. This will not only allow you to override variables at the command line using a `-e variable_name='something-else'`, but also allow you to support other OSes.

If you want to turn something into a variable, but aren't sure where to put it, it's always perfectly reasonable to drop it in `defaults/main.yml`. This is totally safe because it is **ALWAYS** loaded, and is the lowest level of prescedence, which means that literally **ANYTHING** can override that variable, a `set_fact`, entry in `vars/<os-version>.yml`, `include_vars: <var-file-to-include>.yml` or as described above a command-line override.
