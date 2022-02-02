# Computers

There is a **head node**.
The operator (the person doing observing) logs into this (using SSH) and types commands.
It hosts the Redis and Influx database,
and the programs that populate them.
It has a copy of the PanoSETI repo,
and a gcc environment for compiling C++,
and the Hashpipe library.

There are one or more **DAQ nodes**.
Each DAQ node records data from some set of modules.
If there are multiple domes, data from corresponding modules is
sent to the same DAQ node to allow coincidence testing.
Each DAQ node has a copy of "DAQ software" which includes
the Hashpipe-based DAQ program, and one or two control scripts.
The DAQ nodes don't need a desktop or gcc tools.
The operator doesn't normally log into the DAQ nodes.

The head node can also be a DAQ node;
the system can consist of a single computer.

The nodes all run Linux.
The nodes don't share file systems.
Files are moved between nodes with rysnc or scp.
Programs can be run on a remote node with SSH.

# Directory structure

Clone the PanoSETI repo (this repo) on the head node.
cd into the **control** directory.
Run all scripts from there.
The files for observation runs will be stored in directories
within control/data:

    panoseti/
        control/
            data/
                obs=lick,start=2021-12-09T19:30:10,run_type=science/
                    (data files)
                obs=lick,start=2021-12-09T21:35:10,run_type=science/
                ...

# Distributing DAQ software

There is a script for copying DAQ software from
the head node to the DAQ nodes.
When there is an update to the software,
compile it on the head node and run this script.
