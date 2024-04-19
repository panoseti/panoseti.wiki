# Introduction
This describes how to configure a DAQ node.  We assume Ubuntu 18.04 or later.

## Setup

Create a user account to use for data recording (typically 'panoseti').

Create a 'data directory' (typically ~panoseti/data).

Create or modify [DAQ config files](Configuration-files#daq-config-daq_configjson) to use this DAQ node.
You'll need to decide which modules should be handled by this node.


## Enable SSH from head node

On the head node, do

    cd .ssh
    ssh-copy-id -i id_ecdsa user@IP_ADDR

where "user" is your username on the DAQ node, and IP_ADDR is its IP address.

## Set up NTP server
   add ntp server to /etc/systemd/timesyncd.conf
   (time1.google.com is used as the ntp server)
   ```
    NTP=time1.google.com
    FallbackNTP=ntp.ubuntu.com
    #RootDistanceMaxSec=5
    #PollIntervalMinSec=32
    #PollIntervalMaxSec=2048
   ```
   Then, we need to restart time sync service
   ```
   sudo systemctl restart systemd-timesyncd.service
   ```
   Last, we need to make sure `System clock synchronized` is `yes`, and `NTP service` is `active`
   ```
   panoseti@daq1:~$ timedatectl status
                   Local time: Thu 2024-04-18 22:43:21 PDT
               Universal time: Fri 2024-04-19 05:43:21 UTC
                     RTC time: Fri 2024-04-19 05:43:21
                    Time zone: America/Los_Angeles (PDT, -0700)
    System clock synchronized: yes
                  NTP service: active
              RTC in local TZ: no
   ```
## Install HASHPIPE

See:  https://casper.astro.berkeley.edu/wiki/HASHPIPE

First clone the git repository.

    git clone http://astro.berkeley.edu/~davidm/hashpipe.git

To build the code from you'll need autoconf, automake, and libtool:

    sudo apt update
    sudo apt-get install autoconf
    sudo apt-get install automake
    sudo apt-get install libtool

Go into the hashpipe directory and run the following.

    cd src
    autoreconf -is
    ./configure
    make
    sudo make install

If hashpipe is unable to compile and install, it could be due to warnings being treated as errors during compilation.
To fix this issue, comment out -Werror within the hashpipe make file to compile and install successfully.

Instead of ”sudo make install”, you can also run ”make staging”, which will perform a local install to a directory named ”staging” under the ”src” subdirectory. 

Installation of rb-hashpipe or ruby-hashpipe, which is a collection of ruby script used to monitor hashpipe, is recommended but  not  required. 
  This  is  highly  recommended  if  you  are  planning  to change the source code to ensure that you are getting the correct behavior once the code has been changed.  To install:

    ### download rb-hashpipe
    git clone https://github.com/david-macmahon/rb-hashpipe.git
    ### install rvm from https://rvm.io/rvm/install
    gpg --keyserver hkp://keys.gnupg.net –-recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    curl -sSL https://get.rvm.io | bash
    curl -sSL https://get.rvm.io | bash -s stable –-ruby
    source  .rvm/scripts/rvm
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


