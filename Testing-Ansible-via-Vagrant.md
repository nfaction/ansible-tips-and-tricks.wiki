# Testing Ansible with Vagrant Virtual Machines
## Pre-reqs

Please take a moment to install these system requirements to run the Ansible in this repository.

General instructions can be found here:

* Virtualbox: <https://www.virtualbox.org/wiki/Linux_Downloads>
* Vagrant: <https://www.vagrantup.com/downloads.html>

### Mac
1. Install Virtualbox

	```
	brew install Caskroom/cask/virtualbox
	```

1. Install Vagrant

	```
	brew install Caskroom/cask/vagrant
	```

### Linux

Below is a quick example of an older Debian based OS install

1. Install Virtualbox: <http://www.howopensource.com/2013/04/install-virtualbox-ubuntu-ppa/>
1. Install Vagrant

	```
	sudo apt-get install vagrant
	```

## Install Ansible

Since it's not uncommon to pin Ansible to a certain version, or need and older version to work with an older Ansible repository, it is strongly recommended that you Ansible inside a Virtual Environment (`virtualenv`)

### Latest Ansible version

```
# Install virtualenv
pip install virtualenv virtualenvwrapper

# Create VirtualEnv
cd ~/

virtualenv ansible-2

. ~/ansible-2/bin/activate

# Install Ansible
pip install ansible
```

### Ansible version 1.9

```
# Install virtualenv
pip install virtualenv virtualenvwrapper

# Install Ansible
cd ~/

# Create VirtualEnv
virtualenv ansible-1-9

. ansible-1-9/bin/activate

# Install Ansible
pip install ansible==1.9.3
```

## Basic Ansible Ping Demo using Vagrant

1. Clone this repository and launch your VM to get started:
    
    ```
    # Clone this repository
    git clone https://github.com/nfaction/ansible-tips-and-tricks.git
    cd ansible-tips-and-tricks/
    
    # cd to the Vagrant directory
    cd examples/vagrant
    
    # Start up your test Ansible VM (Yes, I know this is an older Ubuntu 14, it's easier to use for this demo.)
    vagrant up
    
    # Verify that vagrant box is ssh-able
    vagrant ssh
    
    # If you get a prompt like this: "vagrant@vagrant-ubuntu-trusty-64:~$", exit
    exit
    ```
	
1. Change into Ansible Deployment directory

	```
	cd ../
	```
	
1. Create Ansible VirtualEnvs for 2.0 and 1.9 as shown [here.](docs/ansible/install.md)

1. Activate Ansible 2.0 Environment

1. Now that your Vagrant box is up, set up SSH keys

	```
	# Test logging in via SSH
	ssh -p 2222 vagrant@127.0.0.1
	# Enter password: 'vagrant'
	exit
	
	# Try to Ansible ping (Password: vagrant)
	ansible single-box -i hosts -m ping -u vagrant --ask-pass
	
	# Copy in SSH keys
	ansible-playbook playbooks/copy_ssh_keys.yml -i hosts --limit single-box --ask-pass -u vagrant
	
	# Test SSH login as 'root'
	ansible examples -m ping -i hosts --limit single-box -u root
	```
	
## What just happened

1. How do `hosts` files work?  And how does 1.9 vs 2.0 differ.

	```
	vim hosts_1.9
	vim hosts_2
	```
	
	Please take note of the symbolic link for `hosts`
	
	```
	hosts -> hosts_2
	```
	
1. Take note of how the `limit` is used to prevent non-running hosts from failing.
1. Demo SSH and NTP playbooks
2. Show how `group_vars` are used
3. Start up other Vagrant boxes to demo multiple OSes
4. Re-run Ansible to reflect differences.
5. Walk through Ansible examples and show how each sub-directory is used within Ansible
