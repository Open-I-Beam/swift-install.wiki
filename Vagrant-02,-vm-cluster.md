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

# Vagrantfile implementation