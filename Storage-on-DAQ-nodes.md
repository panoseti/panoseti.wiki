DAQ nodes can have multiple disks.
The goal is to increase total write speed,
so that a single DAQ node can handle multiple modules
all generating data a high rate.

How to configure these disks?
One approach would be to RAID them.
We've decide to use a different approach,
in which data from different modules is written to different disks.
This requires some work to set up, but it avoids the hardware and software complexity of RAID.

To do this:
* Decide which disk each module should go to.  Say, for example, the node has a second disk mounted at ```mnt/diska``` and you want modules 0 and 1 to go there.
* Create a directory on the 2nd disk for each module that goes there, e.g. ```/mnt/diska/data/module_0```.
* For each module that goes to the 2nd disk, create a symbolic link ```module_N``` in the data directory, pointing to the module's directory on the 2nd disk.

This might result in the following structure:
```
~panoseti/data/
   module_0/     # symlink to /mnt/diska/data/module_0
   module_1/     # symlink to /mnt/diska/data/module_1
/mnt/diska/data/
   module_0/
   module_1/
```

You don't need to do anything for modules that go to the main volume;
the control scripts will create ```module_N``` directories for these.

Note: this approach doesn't use JSON configuration files.
The complexity of doing so would outweigh the benefit.
