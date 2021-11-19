This document summarizes the data acquisition system.

# Computers

There is a single **head node**.
It hosts the Redis and Influx database,
and the programs that populate them.
It has a copy of the PanoSETI repo,
and a gcc environment for compiling C++.

There are one or more **DAQ nodes**.
Each DAQ node records data from some set of modules.
If there are multiple domes, data from corresponding modules is
sent to the same DAQ node to allow coincidence testing.
Each DAQ node has a copy of "DAQ software" which includes
the Hashpipe-based DAQ program, and one or two control scripts.

The nodes all run Linux.
The DAQ nodes don't need a desktop or gcc tools.

The nodes don't share file systems.
The only way to move files is rysnc or scp.
The only way to run programs is ssh.

# Distributing DAQ software

There is a script for copying DAQ software from
the head node to the DAQ nodes.
When there is an update to the software,
compile it on the head node and run this script.

# A recording run

A recording run has four parts: start, monitor, stop, and collect.

## Start
* Power up the quabos if needed.
* Boot quabos if needed
* Set DAQ mode in the quabos: tell them what data to generate.
* Set DAQ target in the quabos: tell them the IP addr of the appropriate data recorder.
* Use rsync to distribute configuration files to the DAQ nodes
* Create a name for the run (the directory name where its files will end up).
* Use ssh to run a script on each DAQ node that starts the DAQ program.
  The parameters include the name of the run.

## Monitor

While a run is in progress you can monitor it by running a script on the head node.
This in turn uses ssh to run a script on each DAQ node,
returning e.g. file sizes.

We could have a fancier program that would copy all or part of data files
from each DAQ node, so that we could show pictures of data.
This would be done via a web interface using existing PHP code.

## Stop

The script to stop a run does the following:

* Use ssh to run a script on each DAQ node that stops the DAQ program
 (by sending it a signal, and waiting for it to exit).
* Stop the housekeeping recorder.

## Collect

The collect script copies all data files from the run directory
on each DAQ node to the run directory on the head node.
It optionally deletes the files on the DAQ nodes.

# Debugging the DAQ program

The start script has an option telling it to start the quabos,
and have them generate data,
but not start recording data.
You can then log into a DAQ nodes
and manually start/stop the DAQ program.