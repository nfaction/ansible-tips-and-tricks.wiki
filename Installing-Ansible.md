Since it's not uncommon to pin Ansible to a certain version, or need and older version to work with an older Ansible repository, it is strongly recommended that you Ansible inside a Virtual Environment (`virtualenv` or VENV)

Ansible is under heavy development, and certain Ansible modules you may want use may work much better under certain versions than latest, which is why we recommend running in a VENV.

## Pre-requirements

Be sure that `pip` is installed. A simple way to do this is through `easy_install`.

``` bash
$ sudo easy_install pip
```

After pip has been installed, it's highly recommended to install Ansible inside a Python Virtual Environment. Do this by running this:

``` bash
# Install virtualenv
pip install virtualenv

# OPTIONAL: Install virtualenvwrapper to quickly switch between VENVs
pip install virtualenvwrapper
```

For simplicity of this documentation, we suggest installing Ansible inside a VENV in your home directory.

Full installation instructions can be found here: [Ansible Installation Documentation](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#latest-releases-via-pip)

## Latest Ansible version

To use the `examples` Ansible in this repository, please set up this VENV.

``` bash
# Use home for simplicity
cd ~/

# Create and source the VENV
virtualenv ansible-2

. ~/ansible-2/bin/activate

# Install Ansible
pip install ansible
```

## Ansible version 1.9

To use the `examples` Ansible in this repository, please set up this VENV.

``` bash
# Use home for simplicity
cd ~/

# Create and source the VENV
virtualenv ansible-1-9

. ~/ansible-1-9/bin/activate

# Install Ansible
pip install ansible==1.9.3
```

## Troubleshooting Pip

Here are some issues you may run into...

* Older version of `pip` and `setuptools`

    ``` bash
    # Fix: Activate your VENV (If applicable)
    pip install -U pip
    pip install -U setuptools
    ```

* Pip fails due to `http://pypi.python.org/simple` endpoint issue:

    ``` bash
    # Fix: upgrade pip to fix permanently
    pip install -U pip -i https://pypi.python.org/simple/
    ```

* If you get pypi SSL errors TLSv1.1:
    
    ``` bash
    # Fix: Activate your VENV (If applicable)
    curl https://bootstrap.pypa.io/get-pip.py | python
    ```

