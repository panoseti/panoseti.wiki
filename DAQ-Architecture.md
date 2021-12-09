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

# Debugging the Hashpipe program

The start script has an option telling it to start the quabos,
and have them generate data,
but not start recording data.
You can then log into a DAQ nodes
and manually start/stop the DAQ program.