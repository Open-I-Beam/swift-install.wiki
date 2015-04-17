# [Vagrant](https://www.vagrantup.com/)
Vagrant is a framework , to bring-up an arbitrary number of vm's , and provision them ,using known provisioning methods  (puppet , chef , ansible , salt ...) , according to your needs , using ruby script.

### [Vagrantfile](http://docs.vagrantup.com/v2/vagrantfile/index.html)
A ruby script that defines your vm/vm's.

Vagrant uses by default [Virtualbox](https://www.virtualbox.org/) , as a [vm hypervisor](https://www.wikiwand.com/en/Hypervisor) , and that what is currently used in a project, however other hypervisors , can be used with Vagrant (built in plugins) , and adding [kvm](http://www.linux-kvm.org/page/Main_Page) support is planned.

