# Motivation

Using vagrant as-is may be cumbersome.
The aim was to create a clear configuration file , which defines the cluster , as an input to vagrant.
Which will be 
* easily editable
* define arbitrary number of machines
* give those machines , easily calculable ips
    * such that , they can be accessed both from host , and mutually

# Config file

As a result I defined the following [config file](https://github.com/Open-I-Beam/swift-install/blob/master/inventory/vagrant/swift_config.json) , with the following [format](https://github.com/Open-I-Beam/swift-install/wiki/Vagrant-03,-config-file) 

# General purpose usage ( without ansible )

You can use the [Vagrantfile](https://github.com/Open-I-Beam/swift-install/blob/master/Vagrantfile) from this project, separated from swift installation  , just to create easily a vagrant vm cluster , for that purpose:
* Download or [package](http://docs.vagrantup.com/v2/virtualbox/boxes.html) your desired boxes
* from the Vagrantfile comment out (or fill in with your ansible stuff) the content of the ansible_provision function
    * for example:
    ```
    def ansible_provision(server)
           #server.vm.provision :ansible do |ansible|
           #ansible.playbook = "main-vagrant.yml"
           #ansible.inventory_path = "inventory/vagrant/swift_dynamic_inventory.py"
           #ansible.sudo = true
           #ansible.verbose = 'vvvv'
           #ansible.limit = 'all'
           #end  
     end
     ```
* You can change the location of the config file in Vagrantfile by editing the following line:
    ```
    file = File.read('inventory/vagrant/swift_config.json')
    ```
* Edit config file (see above)
* **vagrant up**

# [Vagrantfile](https://github.com/Open-I-Beam/swift-install/blob/master/Vagrantfile) implementation

Read [here](https://github.com/Open-I-Beam/swift-install/wiki/Vagrant-04,-the-implementation-,-and-tips) , the implementation details , and tips for your own Vagrantfile creation.