Here are some examples or running ad-hoc Ansible commands.

The basic syntax consists of `ansible` then the host group from your `hosts` file, `-m <module-name>`, and optionally providing arguments via `-a "your-arguments/module-parameters"`

## Simple Module Usage

Ping hosts (verify that Ansible can ping the host, if this fails, check your configs/hosts file and SSH connectivity to the host)
  
``` yaml
# A host or group of hosts
ansible <host-group> -m ping

OR

# A large set of hosts, where some boxes may be down
ansible <host-group> -m ping \
                     -T <ssh-timeout-in-secs>
```

Display all gathered facts of host(s)
  
``` yaml
ansible <host-group> -m setup | less
```

Display a subset of gathered facts based on a filter
  
``` yaml
ansible <host-group> -m setup \
                     -a "filter=ansible_distribution*"
```

## Advanced Module Usage
  
Copy SSH key manually (Note: this assumes you have root password access. If not, modify `user=` to point to your specified user. Also `-k` will prompt for ssh password.)

``` yaml
# Pass the key as a string
ansible <host-group> -k -m authorized_key \
                     -a 'user=root        \
                         state=present    \
                         key="ssh-rsa AAAA...XXX == root@hostname"'

OR

# Pull contents from your local ssh pub-key file
ansible <host-group> -k -m authorized_key \
                     -a 'user=root        \
                         state=present    \
                         key={{ lookup("file", "~/.ssh/id_rsa.pub") }}'
```
	
Modify file using `lineinfile`

``` yaml
ansible <host-group> -m lineinfile                    \
                     -a "dest=/etc/group              \
                         regexp='^(users:x:100:)(.*)' \
                         line='\1ldapusername,\2'     \
                         state=present                \
                         backrefs=yes"
```

## Running Ansible as a different user

There are multiple ways to control which user account is used when executing Ansible.

### Specifying differnt user or login at CLI

This has changed drastically between Ansible versions pre-2.0 and post 2.0

Follow this [link](http://docs.ansible.com/ansible/become.html#for-those-from-pre-1-9-sudo-and-su-still-work) to see how this can be done.

When running from the command line, one can just specify which user account to run against directly.  Please note that specifying a user can sometime conflict with a user defined in `/etc/ansible/hosts`

Specifying a user:

``` yaml
ansible-playbook playbooks/atmo_playbook.yml --user atmouser
```

Using a specific `SSH` private key:

``` yaml
ansible -m ping hosts --private-key=~/.ssh/keys/id_rsa -u centos
```

### Override Ansible Paramiko with `~/.ssh/config`

You can override Ansible entirely by modifying a user's `~/.ssh/config`.

When using vagrant VMs, the host identity may change frequently, so it may be useful to prevent any `known_hosts` checking, etc.

``` yaml
Host <ansible-target-host-ip/dns>
    UserKnownHostsFile /dev/null
    StrictHostKeyChecking no
    PasswordAuthentication no
    IdentitiesOnly yes
    LogLevel FATAL

```

You may want to tunnel to a host via ssh, or some other means as well.

``` yaml
Host <ansible-target-host-ip/dns>
  ProxyCommand ssh -q -W %h:%p <ssh-accessible-host-to-proxy-through>
```

## Passing Variables via CLI

Variables can be pesky, but sometimes are required to be passed in via the CLI.  Any variable can be set via the command line.  Often the command line is the be all, end all, in variable overrides. There is a hierarchy of how variables are determined can be found [here.](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#variable-precedence-where-should-i-put-a-variable)

The short of it is that CLI always wins, `<role-name>/defaults/main.yml` is the lowest level and can be overriden by anything, including `set_fact` module.

Overriding a role variable:

``` bash
# Override a default variable for special cases
ansible-playbook playbooks/ssh.yml -e 'ssh_port=2222'
```

Passing a list to a role/playbook:

``` bash
# Passing a list that would normally look like this:
#
# test_list:
#   - 1
#   - 2
#   - 3
#
ansible-playbook -c local -i localhost, test.yml --extra-vars='{"test_list": [1,2,3]}'
```

## Limiting hosts for Playbook Runs

When writing Ansible, sometimes it is tedious to make a change in a `playbook` or `task`, then run the `playbook`  It can sometimes be very helpful to run a module directly as shown above, but only against a single development host or even a subset of hosts.

### Displaying a list of target hosts before running

Sometimes host groups can be very large, and it can be extremely important to know which hosts you are actually going to target with your command.

Here's an example:

``` bash
# This command will show which hosts will be targeted, once per play.
ansible-playbook playbooks/PLAYBOOK_NAME.yml --limit 'host-group-1' --list-hosts
```

### Limit to one or more hosts

This is required when one wants to run a `playbook` against a host group, but only against one or more members of that group.

Limit to one host

``` bash
# Target ONLY host1, where host1 would be defined in your hosts file
ansible-playbook playbooks/PLAYBOOK_NAME.yml --limit 'host1'
```
	
Limit to multiple hosts (In some cases. a comma `,` can be used instead of a `:`)

``` bash
# Target ONLY host1, and host2
ansible-playbook playbooks/PLAYBOOK_NAME.yml --limit 'host1:host2'
```

Negated limit. **NOTE:** Single quotes MUST be used to prevent bash interpolation.

``` bash
# Target ALL hosts EXCEPT host1
ansible-playbook playbooks/PLAYBOOK_NAME.yml --limit 'all:!host1'
```

Limit to host group

``` bash
# Target the Ansible host group group1
ansible-playbook playbooks/PLAYBOOK_NAME.yml --limit 'group1'
```

## Limiting Play/Task/Role executions with Tags

Limit to all tags matching `install`

``` bash
# Run ONLY tasks with tag install
ansible-playbook playbooks/PLAYBOOK_NAME.yml --tags 'install'
```

Skip any tag matching `sudoers`

``` bash
# Skip ALL tags except for tasks tagged with sudoers
ansible-playbook playbooks/PLAYBOOK_NAME.yml --skip-tags 'sudoers'
```

## Troubleshooting Ansible

Somtimes Ansible cache can get stale, or you might have some bad syntax, below are some troubleshooting steps.

### Busted Cache

Sometimes Ansible has a tendency to hold on to variables too long, which causes Ansible to think that a task/operation had already been done or changed when in fact it didn't.

This can be done like this:

``` bash
ansible-playbook playbooks/PLAYBOOK_NAME.yml --flush-cache
```

#### Checking Redis

A simple fix is to flush the `redis` cache during a code execution. *NOTE:* this only applies if `fact_caching = redis` NOT `memory`. If using `memory` flush-cache will still help, but cache is handled differently in `redis`.

*NOTE:* Only perform these steps if you have `fact_caching = redis` set in your `ansible.cfg`

Command reference: <http://redis.io/commands>

Sometimes it may be neccessary to manually check Redis for gathered facts from a remote host.  Redis is the default back-end for Ansible and usually is running as a server under `127.0.0.1`.  One can check Redis by performing the following steps:

1. Log in to Ansible controller, if Ansible is not running on your local machine
1. Login to Redis
	
	``` bash
	redis-cli
	```
	
1. List all stored entries for Ansible

	``` bash
	KEYS ansible*
	```	

1. Find the entry for the remote host and display the gathered facts for that host

	``` bash
	MGET "ansible_factsXXX.XXX.XXX.XXX"
	```

1. Exit Redis

	``` bash
	quit
	```

Manually flushing controller's redis cache

``` bash
ansible localhost -m redis -a "command=flush flush_mode=all" -c local
```

Running Redis on OS X as a daemon

<http://naleid.com/blog/2011/03/05/running-redis-as-a-user-daemon-on-osx-with-launchd>

### Check for bad syntax

One can check to see if code contains any syntax errors by running the playbook.

Check for bad syntax:

``` bash
ansible-playbook playbooks/PLAYBOOK_NAME.yml --syntax-check
```

### Running a playbook in dry-run mode

Sometimes it can be useful to see what Ansible might do, but without actually changing anything.  

One can run in dry-run mode like this:

``` bash
ansible-playbook playbooks/PLAYBOOK_NAME.yml --check
```

## When all else fails

### Modules

Sometimes Ansible just can't cut performing a task using the built-in modules.  Raw module to the rescue!

Using `raw` module to run command similar to running directly via `SSH`:

``` bash
# Install an Ansible Python dependency via raw, since paramiko will fail otherwise
ansible <host-group> -m raw -s -a "yum install libselinux-python -y"
```

Other times, Ansible's modules either aren't well defined yet, or simply do not exist.  This is a use case for using `shell` and `command` modules.  More information for [shell](http://docs.ansible.com/ansible/shell_module.html) and [command](http://docs.ansible.com/ansible/command_module.html) modules.

The main differences between the two comes down to what kind of command one wishes to run.  If the command uses IO redirection of ANY sort, use `shell`.  If the command only contains CLI flags, `command` module will suffice.



## Write your own module
There is a wealth of modules available, and writing your own should only be done as an absolute last resort.

If you still wish to write your own, take a look at the docs here: <http://docs.ansible.com/ansible/developing_modules.html>
