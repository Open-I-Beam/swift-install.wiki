# For cluster deployment 
* Python >= 2.4
* [Ansible](http://docs.ansible.com/intro_installation.html) >= 1.9.1 (or bleeding edge version should also work)    
in general ansible 1.9 .. 2.01 [has some bug related to delegate_to instruction](https://github.com/ansible/ansible/pull/10701) , when the user of the delegated machine is not default ( usually root ).    
**UPDATE: now it is fixed and 1.9.1 works correctly, when installed from pip**
    * to install ansible 1.9.1
        * ubuntu             
            * apt-get install libyaml-dev
            * apt-get install python-pip
            * apt-get install python-dev
            * apt-get install sshpass     
        * pip install ansible==1.9.1 --upgrade
* an ansible module [keystone_service](https://github.com/openstack-ansible/openstack-ansible-modules/blob/master/keystone_service) , checked out into openstack-ansible-modules directory. 
    * to do so just run:    
      cd provisioning   
      git clone https://github.com/openstack-ansible/openstack-ansible-modules 
    * In a current implementation , we add all the proxies , as endpoints to keystone.   
      I doubt if its correct or not , but that what we chose to do.   
      The ansible module prevents us doing this for some reason , so in a case you have more then one proxy server ,     
      just edit the module: [provisioning/openstack-ansible-modules/keystone_service](https://github.com/openstack-ansible/openstack-ansible-modules/blob/master/keystone_service) and comment out the if in [188](https://github.com/openstack-ansible/openstack-ansible-modules/blob/master/keystone_service#L188) , and its whole else section , then fix the indent to look like this:
```python
    #if endpoint is None:
    endpoint = keystone.endpoints.create(region=region,
                                             service_id=service.id,
                                             publicurl=public_url,
                                             adminurl=admin_url,
                                             internalurl=internal_url)
    return (True, endpoint.id)
    #else:
    #    msg = "keystone v2 API doesn't support updating endpoints"
    #    raise ValueError(msg)
```



# For vagrant simulated cluster additionally 
* [Vagrant](http://docs.vagrantup.com/v2/installation/) >= 1.7.2
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads) >= 4.3

# Additional
For editing ansible yaml files ( all playbooks are written in ) in vim I recommend the following plugin
* [vim-ansible-yaml](https://github.com/chase/vim-ansible-yaml)