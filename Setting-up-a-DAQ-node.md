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


## Notes

Some scripts such as the GPS receiver might need certain permissions to access certain ports like for USB. To solve this issue you will need to add the user to the dialout group

    sudo usermod -a -G dialout $USER