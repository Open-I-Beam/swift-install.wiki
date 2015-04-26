1. Everything you can do in ruby , you can do in vagrant == **everything**
    * you can easily parse json , yaml or any other format , hence can easily define a [config file](https://github.com/Open-I-Beam/swift-install/wiki/Vagrant-03,-config-file) 
    ```ruby
require 'json'
file = File.read('inventory/vagrant/swift_config.json')
$config_hash = JSON.parse(file)
$config_hash = $config_hash["vagrant"]    
    ```
