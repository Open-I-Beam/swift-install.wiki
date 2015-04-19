# [Config file format](https://github.com/Open-I-Beam/swift-install/blob/master/inventory/vagrant/swift_config.json)

* A JSON file with a **"vagrant"** dicitionary , with the following fields:
    * **"cpus"** - global number of cpus to allocate for each machine
        * overridden by a parameter within specific machine section
    * **"memory"** - global number of ram to allocate for each machine in MB
        * overridden by a parameter within specific machine section
    * **"ip_prefix"** - the prefix , of a private ips that will be sequentially allocated for all the machines from 2 to #total_machines + 1 , make sure that this prefix does not collide with other , private interfaces on the host
    * **"box"** - the entry in the **"boxes"** dictionary , to assign to machines globally
        * overridden by a parameter within specific machine section
    * **"boxes"** -  
    * **"machines"** , a dictionary of dictionaries , every entry represents a set of identically configured  machines