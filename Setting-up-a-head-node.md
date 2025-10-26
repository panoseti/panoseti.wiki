This describes how to configure a head node.

## Install Hashpipe

This is described [here](wiki/Setting-up-a-daq-node)

## Install Python and necessary libraries

There are several python libraries needed to communicate with redis ,influxdb and so on

    sudo apt install update
    sudo apt install build-essential
    sudo apt install libsnmp-dev
   
 The python version should be 3.9.   
 [Miniconda](https://docs.conda.io/en/latest/miniconda.html) is suggested for setting up the python3.9 environment.  


## Install the PanoSETI software

Run

    git clone --depth=1 https://github.com/panoseti/panoseti.git
    cd panoseti
    git submodule init
    git submodule update
    cd panoseti/control/packages
    pip install -r requirements.txt

In the panoseti/ directory, run

    git clone https://github.com/Tencent/rapidjson.git

Then run make in panoseti/.

## Install gnuplot
```
sudo apt install gnuplot
```
## Install Redis
Redis can be installed by running the following commands

    sudo apt update
    sudo apt install redis-server

Because we are running on a linux machine we will need to make a change to the redis.conf file. Open the file using your preferred text editor

    sudo vim /etc/redis/redis.conf

Inside  the  file,  find  the  supervised  directive.   This  directive  allows  you  to  declare  an  init  system to manage Redis as a service, providing you with more control over its operation.  The supervided directive is set to no by default.

Within /etc/redis/redis.conf

    ...
    # If you run Redis from upstart or systemd, Redis can interact with your
    # supervision tree.  Options:
    # supervised no - no supervision interaction
    # supervised upstart - signal upstart by putting Redis into SIGSTOP mode
    # supervised systemd - signal systemd by writing READY=1 to NOTIFYSOCKET
    # supervised auto - detect upstart or systemd method based on
    # UPSTARTJOB or NOTIFYSOCKET environment variables
    # Note:  these supervision methods only signal ”process is ready.”
    # They do not enable continuous liveness pings back to your supervisor.
    supervised systemd
    ...

Lastly you want to test Redis to ensure that it is working.  You can do so by running

    sudo systemctl status redis

## Install InfluxDB

source:  https://docs.influxdata.com/influxdb/v1.7/introduction/installation/

To install you will want to get the package and install it.  You can also start the service so that influx will initialize on startup

    wget https://dl.influxdata.com/influxdb/releases/influxdb_1.8.10_amd64.deb
    sudo dpkg -i influxdb1.8.10amd64.deb
    (or just run `sudo apt install influxdb`)
    sudo service influxdb start
    sudo systemctl unmask influxdb.service
    sudo systemctl start influxdb

## Install Grafana

Go to https://grafana.com/docs/grafana/latest/setup-grafana/installation/ and follow the instructions to install Grafana.

To get the PANOSETI dashboards, run 

    git clone https://github.com/panoseti/panoseti_docker.git

Then, in the panoseti_docker/grafana/grafana_provisioning folder, run

    sudo ./panoseti_grafana_update_provisioning.sh

By default, the username and password are both "admin".
If you encounter login issues, run:

    sudo grafana-cli --homepath "/usr/share/grafana" admin reset-admin-password admin

Login with admin/admin, then promptly change the password.

## Install apache2  

Run the following commands to install apache2

    sudo apt update
    sudo apt install apache2
    sudo apt install php

To be able to add comments to the data sets, we need to run:  
```
sudo usermod -a -G panosetigraph www-data  
```

For the security, we need to get certificate from letsencrypt.  
Please follow the instructions here:  
https://certbot.eff.org/instructions?ws=apache&os=ubuntufocal  

## Install C libraries

### Hiredis Libraries
source:https://github.com/redis/hiredis

    sudo make 
    sudo make install

run sudo ldconfig after installation to cache the library

## Create SSH keys

To communicate with DAQ nodes you'll need an SSH key pair.

    cd .ssh
    ssh-keygen -t ecdsa -b 521

## USB port permissions

Some scripts such as the GPS receiver might need certain permissions to access certain ports like for USB.
To solve this issue you will need to add the user to the dialout group

    sudo usermod -a -G dialout $USER

## White Rabbit software

You need to install some binary libraries (apt-get)
and Python libraries (pip3).
Instructions are
[here](https://github.com/panoseti/panoseti/blob/master/doc/Panoseti_SNMP_User_Manual_V1.1.pdf).