{

"vagrant" : {
  "machines" : {
    "proxy" : {
      "num":2 
    },
    "storage" : {
      "num":2,
      "disk":2,
      "disk_size":32
    },
    "client" : {
      "num":1
    },
    "dockerhub" : {
      "num":0
    }
  },
  "boxes" : {
    
    "centos7" : {
      "box": "centbox" , 
      "disk_controller" : "SATA Controller"
    },

    "ubuntu1404" : {
      "box": "ubuntu/trusty64" , 
      "box_url" : "https://vagrantcloud.com/ubuntu/boxes/trusty64",
      "disk_controller" : "SATAController"
    }
  
  }
}