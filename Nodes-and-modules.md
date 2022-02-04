A PanoSETI observatory includes one or more computing "nodes".
The nodes run Linux.
They don't share file systems.
Files are moved between nodes with scp.
Programs are run on remote nodes using ssh.

# Head node

Users control a PanoSETI observatory by logging into a "head node" via SSH,
and typing commands.

The head node must be connected to the GPS receiver (via RS232).

Currently, the computers we use as head nodes (at Lick and UCB)
have accounts ("panoseti" and "panosetigraph") that we use.
In the future we may use other accounts, or add per-user accounts.

In any case, you run commands in the "control" directory of a
copy of the PanoSETI repo.
You can clone your own copy of this repo if you like.

When you do observing, you'll need to make your own versions of
various [configuration files](wiki/Configuration-files).
We recommend that you use Github to keep track of these.

* Give your config files names like "daq_config_lick_david_2.json".
 Add these files to the repo and commit them regularly.
* As you work, make symbolic links to the config files you're using.
 For example, link "daq_config.json" to "daq_config_lick_david_2.json":

    ln -s daq_config_lick_david_2.json daq_config.json

The data files you record will be stored in a "data directory"
that you specify in the daq_config.json config file.
This generally should be under your home directory
(not in the panoseti/control directory).
All files created in the recording process are stored in this directory.

# DAQ nodes

A PanoSETI observatory has one or more **DAQ nodes**,
which receive data from quabos, process it, and write it to files.
This is done using a program called "hashpipe".


Each DAQ node has a user account and a data directory;
these must be specified in your daq_config.json config file.
That's all that you (the user) need to know about DAQ nodes.
Typically you never need to log into them.

Each DAQ node has a copy of DAQ-related software,
including the hashpipe program and some Python scripts.
This is stored in the data directory,
and is copied from the head node to the DAQ nodes
by the configuration script config.py.

The head node can also be a DAQ node;
the system can consist of a single computer.

# Modules

An observatory has some number of "modules", each of which consists
of a mobo board and 1 to 4 quabos.
Each module has a "base IP address".
The IP addresses of its quabos are consecutive starting from this.

Each module has an integer ID.
This is bits 2..9 of its base IP address; IDs range from 0 to 255.

Your daq_config.json file specifies the set of modules handled by each DAQ node.
If there are multiple domes, data from corresponding modules is
typically sent to the same DAQ node to allow for coincidence testing. 
