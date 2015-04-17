# [Vagrant](https://www.vagrantup.com/)
Vagrant is a framework , to bring-up an arbitrary number of vm's , and provision them ,using known provisioning methods  ([puppet](https://puppetlabs.com/) , [chef](https://www.chef.io/chef/) , [ansible](http://www.ansible.com/home) , [salt](http://saltstack.com/community/) ...) , according to your needs , using [ruby](http://en.wikipedia.org/wiki/Ruby_(programming_language)) script called Vagrantfile.

## [Vagrantfile](http://docs.vagrantup.com/v2/vagrantfile/index.html)
A ruby script that defines your vm/vm's.

Vagrant uses by default [Virtualbox](https://www.virtualbox.org/) , as a [vm hypervisor](http://en.wikipedia.org/wiki/Hypervisor) , and that what is currently used in a project, however other hypervisors , can be used with Vagrant (built in plugins) , and adding [kvm](http://www.linux-kvm.org/page/Main_Page) support is planned.

## Vagrant usage in a couple of sentences

* **BOXES**: Download basic vagrant readonly vm image/images , that are suitable for your hypervisor , that are called [boxes](http://docs.vagrantup.com/v2/boxes.html) (boxes for different distros can be downloaded from [here](http://www.vagrantbox.es/) or from [here](https://atlas.hashicorp.com/boxes/search) or by just google search.).
    * review the vagrant [boxes](http://docs.vagrantup.com/v2/boxes.html) section on how to setup the box.
    * Remember that you can create your own boxes , or save running vagrant instance as a box ( for Virtulabox only ) , using:
        * vagrant package
* **Vagrantfile**: Script your Vagrantfile where for each machine , you specify
    * its box
    * resources
        * cpus
        * ram
        * storage
    * network parameters
        * dhcp
        * public/private
        * etc ...
    * the provisioning method (puppet/chef/ansible ...)
        * the location of provisioning scripts (cookbooks/manifests/playbooks) , for the chosen method
    * etc ...