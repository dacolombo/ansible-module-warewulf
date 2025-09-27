> Note: this module is a work in progress, bugs and breaking changes are expected. The module has been tested with Warewulf 4.6.4-1.

# Warewulf ansible module
This collection of modules should allow to configure warewulf through ansible.

# Test module
Make sure you have warewulf installed and running in the host where you want to run this module.

First, install ansible-core:

```shell
python -m venv venv
source venv/bin/activate
pip install ansible-core==2.19.2
```

Then, you can test the module with something like:

```shell
ANSIBLE_LIBRARY=./library ansible -m node -a "name=n1 ipaddr=192.168.1.11 state=present" localhost -Kb
```
