# [Config file format](https://github.com/Open-I-Beam/swift-install/blob/master/vagrant_config.json)

* A JSON file with a **"vagrant"** dicitionary , with the following fields:
    * **"cpus"**(optional) - global number of cpus to allocate for each machine
        * overridden by a parameter within specific machine section
        * defaults to 1   
    * **"memory"**(optional) - global number of ram to allocate for each machine in MB
        * overridden by a parameter within specific machine section
        * defaults to 1024 
    * **"ip_prefix"** - the prefix , of a private ips that will be sequentially allocated for all the machines from 2 to #total_machines + 1 , make sure that this prefix does not collide with other , private interfaces on the host
    * **"box"**(optional) - the entry in the **"boxes"** dictionary , to assign to machines globally
        * overridden by a parameter within specific machine section
    * **"boxes"** - a dictionary with the following fields:
        * **"box"** - a name of a vagrant box (in a local repo)
        * [**"box_url"**](http://friendsofvagrant.github.io/v1/docs/config/vm/box_url.html) (optional) - a url from where to download a box , or look [here](https://docs.vagrantup.com/v2/vagrantfile/machine_settings.html) , for more information
        * [**disk_controller** (optional)(virtualbox only)](https://www.virtualbox.org/manual/ch08.html#vboxmanage-storageattach) - a type of controller to attach a disk to , if additional storage needed
    * **disk_num** (optional) - a number of additional storage disks to attach.
        * defaults to 0
    * **disk_size** (optional) - a size of each additional storage device in GB.
        * defaults to 4
    * **shell** (optional) - a list of shell commands to run on a machine
        * defaults to []
    * **"machines"** - a dictionary of dictionaries , every entry represents a set of identically configured  machines
        * **\<machine-name\>** -
            * **num** - a number of machines in this group , every machine will have an identical configuration , and named **\<machine-name\>0** .. **\<machine-name\>num-1** , with ips assigned sequentially , in the order of **\<machine-name\>** definitions. Prefixes by **ip_prefix**.
            * **All global parameters except "ip_prefix" , "machines" and "boxes" can be overridden**