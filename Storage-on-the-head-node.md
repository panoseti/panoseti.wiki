The [head node](wiki/Nodes-and-modules#head-node) stores the results of weeks or months of observation.
So it needs lots of disks.

How to configure these disks?
One option would be to RAID them.
This would increase the write speed, reducing the time to copy data from DAQ nodes to head node.
However, if we end up transferring data by moving disks from the observatory to a data center,
it would complicate things.
So we've decided to configure them as separate (non-RAID) volumes.

Originally, there was a single data/ directory on the head node,
and a single analysis/ directory storing analysis results.
We've generalized this design to handle multiple disks.

In the new design, each disk has its own data/ and analysis/ directories,
residing in a parent directory we'll call a "PanoSETI volume", or just "volume".
Data is stored together with its analysis.
If we move a disk, the two will remain together.

The head node at Lick has a main disk containing user home directories.
The PanoSETI volume on this disk is /home/panosetigraph/panoseti_data:
```
/home/panosetigraph/panoseti_data/
    data/
    analysis/
```
There are currently three other disks, mounted at /mnt/data10 etc.
Each of these has a PanoSETI volume:
```
/mnt/data10/
    data/
    analysis
```
NOTE: everything in a PanoSETI volume is visible via the web.
So it would be better to put this in a directory,
in case data10/ is used to store other things.


## Picking what volume to write to

When you do an observing run, your [daq_config.json file](wiki/Configuration-files#daq-config-daq_configjson)
says where to put the data on the head node

```
"head_node_data_dir": "/home/panosetigraph/panoseti_data/data"
```
or
```
"head_node_data_dir": "/mnt/data10"
```

When you do observing, you'll need to keep track of the free space on each of the disks,
and switch to a new disk when one fills up.

## Configuring the web site

All PanoSETI volumes must be symbolically linked from the web directory:
```
/home/panosetigraph/web/
    home -> symbolic link to /home/panosetigraph/panoseti_data
    data10 -> symbolic link to /mnt/data10
    data11 -> symbolic link to /mnt/data11
    ...
```

The main web page (index.php) has a list of these links.
It shows all the observing runs, across all the disks.
As we use more disks, we'll have to create more links,
and add them to index.php
(or maybe use a separate config file listing the volumes).

## Moving disks

Eventually we may
[move data to central servers](wiki/Storage-and-computing-architecture).
We can do this be moving full disks from the head node,
and adding new empty disks.