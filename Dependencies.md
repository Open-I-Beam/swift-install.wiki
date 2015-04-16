# For cluster deployment 
* Python >= 2.4
* [Ansible](http://docs.ansible.com/intro_installation.html) >= 1.6 and <= 1.8 (or bleeding edge version should also work)
in general ansible 1.9 .. 2.01 [has some bug related to delegate_to instruction](https://github.com/ansible/ansible/pull/10701) , when the user of the delegated machine is not default ( usually root ). 
* an ansible module [keystone_service](https://github.com/openstack-ansible/openstack-ansible-modules/blob/master/keystone_service) , checked out into openstack-ansible-modules directory.

# For vagrant simulated cluster additionally 
* [Vagrant](http://docs.vagrantup.com/v2/installation/) >= 1.7.2
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads) >= 4.3