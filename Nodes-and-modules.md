A PanoSETI observatory includes one or more computing "nodes".
The nodes run Linux.
They don't share file systems.
Files are moved between nodes with scp,
and nodes can run programs on other nodes using ssh.

# Head node

One node is designated as the "head node".
The head node must be connected to the GPS receiver (via RS232) and must
have various software installed.
You control a PanoSETI observatory by logging into the head node via SSH
and typing commands.

Currently, the computers we use as head nodes (at Lick and UCB)
have accounts ("panoseti" and "panosetigraph") that we use.
In the future we may use other accounts, or add per-user accounts.

In any case, you run commands in the ```control/``` directory of a
copy of the PanoSETI repo.
You can clone your own copy of this repo if you like.

The head node stores the results of observing runs.
You must [configure its storage](wiki/Storage-on-the-head-node) accordingly.

# DAQ nodes

A PanoSETI observatory has one or more "DAQ nodes",
which receive data from quabos and write it to files,
using a program called "hashpipe".

Each DAQ node has a user account and a data directory;
these must be specified in your daq_config.json config file.
Generally you need to log in to DAQ nodes only to
[configure their storage](wiki/Storage-on-daq-nodes).

Each DAQ node has a copy of DAQ-related software,
This is automatically copied to the node during configuration.

The head node can also be a DAQ node;
the system can consist of a single computer.

# Modules

An observatory has some number of "modules", each of which consists
of a mobo board and 1 to 4 quabos.
Each module has a "base IP address".
The IP addresses of its quabos are consecutive starting from this.

Each module has an integer ID.
This is bits 2..9 of its base IP address; IDs range from 0 to 255.

Each quabo has a 'BOARDLOC,' as explained in [Quabo-packet-interface](https://github.com/panoseti/panoseti/wiki/Quabo-packet-interface).
This is (module ID) * 4 + (quadrant number), where quadrant numbers range from 0 to 3.

The daq_config.json file specifies the set of modules handled by each DAQ node.

