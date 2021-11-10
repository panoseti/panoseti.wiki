# Introduction
This is a manual to describes the necessary steps to get a new machine working with the hashpipe for PANOSETI, which is aptly named HSD_PANOSETI or High Speed Data PANOSETI, as it will be  dealing  with  the  high  speed  data  coming  from  the  telescope.   Details  would  also  be  included regarding  how  to  install  and  use  the  dependent  software  and  details  on  how  to  make  changes  to the source code to adjust to different uses.  The following instructions are meant for a linux/ubuntu machine running Ubuntu 18.04/20.04.  Future versions have not been tested for stability

# Installation
To get the data acquisition software working on a new machine, HASHPIPE, Redis, InfluxDB and their python and c libraries must be installed properly. 

## Installing HASHPIPE
source:  https://casper.ssl.berkeley.edu/wiki/HASHPIPE

First clone the git repository to a local directory.  The home directory is recommend.

    git clone http://astro.berkeley.edu/~davidm/hashpipe.git

This is written by David Macmahon from UC Berkeley.  To build the code from above autoconf, automake, and libtool installed.  This can be installed simply by running the following commands.

    sudo apt update
    sudo apt-get install autoconf
    sudo apt-get install automake
    sudo apt-get install libtool

Once autoconf, automake, and libtool are installed properly, navigate into the hashpipe directory and run the following.

    cd src
    autoreconf -is
    ./configure
    make
    sudo make install

Note that Sometime if hashpipe is unable to compile and install, it could be due to all warnings being treated as errors during compilation. To fix this issue you can attempt to comment out -Werror within the hashpipe make file to compile and install successfully.

Instead of ”sudo make install”, you can also run ”make staging”, which will perform a local install to a directory named ”staging” under the ”src” subdirectory. 

Installation of rb-hashpipe or ruby-hashpipe,  which is a collection of ruby script used to monitor hashpipe,  is  recommended  but  not  required.   This  is  highly  recommended  if  you  are  planning  to change the source code to ensure that you are getting the correct behavior once the code has been changed.  To install follow the following step

    ### download rb-hashpipe
    git clone https://github.com/david-macmahon/rb-hashpipe.git
    ### install rvm from https://rvm.io/rvm/install
    gpg --keyserver hkp://keys.gnupg.net –-recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    \curl -sSL https://get.rvm.io | bash
    \curl -sSL https://get.rvm.io | bash -s stable –-ruby
    source  /.rvm/scripts/rvm
    rvm list known
    rvm install 2.1.10
    rvm use 2.1.10 –-default
    gem install curses
    gem install dev
    gem install bundle
    cd rb-hashpipe
    rake gem
    gem install pkg/***.gem

Note that the existing key might not work without the public key and this might not be fetched automatically and thus when prompted to update the public key using the command ”gpg –keyserverhkp://pool.sks-keyservers.net –recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3”.  Also note that in future versions you might need a higher version of rubyzip and redis so when prompted to, run the following respectively ”gem install rubyzip -v X.Y.Z” and ”gem install redis -v X.Y.Z”, where X.Y.Z is the version number.

## Installing Redis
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

## Installing InfluxDB

source:  https://docs.influxdata.com/influxdb/v1.7/introduction/installation/

To install you will want to get the package and install it.  You can also start the service so that influx will initialize on startup

    wget https://dl.influxdata.com/influxdbv/releases/influxdb1.8.3amd64.deb
    sudo dpkg -i influxdb1.8.3amd64.deb
    sudo service influxdb start
    sudo systemctl unmask influxdb.service
    sudo systemctl start influxdb

## Installing Python and Python libraries
or intall conda environment 
There are only 2 python libraries needed to communicate with redis and influxdb through the following

    sudo install pip
    pip install redis
    pip install influxdb
    pip install pyserial
 The python version should be 3.6.9.   

## Installing C libraries

### Hiredis Libraries
source:https://github.com/redis/hiredis

    sudo make 
    sudo make install

run sudo ldconfig after installation to cache the library


## Building and Testing PANOSETI daq

Clone HSD_PANOSETI from the github repository from above.  Navigate into the HSD_PANOSETI directory and then run the following

    sudo make
    sudo make install
    ./HSD_init

Everything  should  be  running  properly  at  this  point.   You  can  stop  HSD_PANOSETI  from  the terminal by using Ctl+C

If you can see a similar output below everything is working.

    initing  thread 'HSD_net_thread' with databufs 0 and 1
    hashpipe_databuf_create: shared memory key 80010002 already exists

    -----------Start Setup of Input Thread--------------
    -----------Finished Setup of Input Thread------------

    inited   thread 'HSD_net_thread'
    initing  thread 'HSD_compute_thread' with databufs 1 and 2
    hashpipe_databuf_create: shared memory key 80010002 already existshashpipe_databuf_create: shared memory key 80010003 already exists

    -----------Start Setup of Compute Thread--------------
    Created Module Pair: 3.248-251 and 0.4-7
    -----------Finished Setup of Compute Thread-----------

    inited   thread 'HSD_compute_thread'
    initing  thread 'HSD_output_thread' with databufs 2 and 3
    hashpipe_databuf_create: shared memory key 80010003 already exists

    -----------Start Setup of Output Thread--------------
    Save Location: /media/panosetigraph/4TB_SSD/
    Config Location: ./module.config
    ------------------SETTING UP REDIS ------------------
    Connected to Redis

    ---------------SETTING UP DATA File------------------
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=1,bpp=0,dome=0,module=254,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=2,bpp=0,dome=0,module=254,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=3,bpp=0,dome=0,module=254,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=4,bpp=0,dome=0,module=254,seqno=0.pff
    Created Data file for Module 254
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=1,bpp=0,dome=0,module=1,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=2,bpp=0,dome=0,module=1,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=3,bpp=0,dome=0,module=1,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=4,bpp=0,dome=0,module=1,seqno=0.pff
    Created Data file for Module 1
    Use Ctrl+\ to create a new file and Ctrl+c to close program
    -----------Finished Setup of Output Thread-----------

    inited   thread 'HSD_output_thread'
    starting thread 'HSD_output_thread' with databufs 2 and 3
    ---------------Running Output Thread-----------------

    starting thread 'HSD_compute_thread' with databufs 1 and 2

    ---------------Running Compute Thread-----------------

    starting thread 'HSD_net_thread' with databufs 0 and 1

    ---------------Running Input Thread-----------------

## Notes

Some scripts such as the GPS receiver might need certain permissions to access certain ports like for USB. To solve this issue you will need to add the user to the dialout group

    sudo usermod -a -G dialout $USER