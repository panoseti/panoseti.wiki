This document summarizes proposed design the data acquisition (DAQ) system.

# Computers

There is a single **head node**.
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
The operator doesn't normally log into the DAQ nodes.

The nodes all run Linux.
The DAQ nodes don't need a desktop or gcc tools.

The nodes don't share file systems.
The only way to move files between nodes is rysnc or scp.
The only way to run programs on a remote node is SSH.

# Distributing DAQ software

There is a script for copying DAQ software from
the head node to the DAQ nodes.
When there is an update to the software,
compile it on the head node and run this script.

# Anatomy of a recording run

A recording run has four parts: start, monitor, stop, and collect.

## Start

A run is started using the **power.py**, **config.py**, and **start.py** scripts.
These do the following steps:

* Power up the quabos if needed.
* Boot quabos if needed
* Set DAQ mode in the quabos: tell them what data to generate.
* Set DAQ target in the quabos: tell them the IP addr of the appropriate data recorder.
* Use rsync to distribute configuration files to the DAQ nodes
* Create a name for the run (the directory name where its files are written); create the directory.
* Run a program **daq_hk.py** (on the head node) to collect housekeeping, GPS, White Rabbit, and other meta-data and write it to a file
  in the output directory.
  Record this PID of this process in a file.
* Use SSH to run a script **start_daq.py** on each DAQ node that creates
  the output directory and starts the DAQ program.
  The parameters include the name of the run.
  The script records the PID of the DAQ process in a file.

## Monitor

While a run is in progress you can monitor it by running a script **daq_status.py** on the head node.
This has options for getting various types of status.
It in turn uses SSH to run a script **daq_status_aux.py** on each DAQ node,
returning e.g. file sizes.
In can also show current meta/HK data.

We could have a fancier program that copies all or part of data files
from each DAQ node, and then show pictures of data.
This would be done via a web interface using existing PHP code.
For this purpose, it would be desirable for the head node to be accessible from the outside Internet.

## Stop

To stop a run, run **stop_daq.py** on the head node.

* Use SSH to run a script **stop_daq_aux.py** on each DAQ node that stops the DAQ program
 (by sending it a signal, and waiting for it to exit).
* Stop the housekeeping recorder process.

## Collect

The collect script **collect.py** copies all data files from the run directory
on each DAQ node to the run directory on the head node.
It optionally deletes the files on the DAQ nodes.

# Debugging the DAQ program

The start script has an option telling it to start the quabos,
and have them generate data,
but not start recording data.
You can then log into a DAQ nodes
and manually start/stop the DAQ program.