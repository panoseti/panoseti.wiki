This is a proposal for a high-level interface for controlling a PanoSETI telescope.
A telescope consists of:
* One or more domes, each with one or more modules.
* One or more data recorder computers.
* A head node (where control scripts are run).

This is based on the Matlab-based system developed by Jerome.
Goals of the new version:

* Easy to use, even for complex configurations (e.g. lots of modules and data recorders).
* All configuration info is in [JSON config files](wiki:Configuratin-files), not source code.
* Written in Python (open source, more widely used than Matlab).
* Runs on Linux, on the command line.
* Everything is scriptable (even the top-level commands).

## Commands

To do an observing run:
1. Turn on Quabo power: ``power.py on``
1. Boot the Quabos: ``config.py --reboot`` (see below).
1. Start/stop recording data: ``start.py`` (see below).
1. Turn off Quabo power: ``power.py off``

Steps 2 and 3 can be repeated as needed.

## config.py

This script configures Quabos.  Options:

``--show``: show list of domes/modules/quabos.  Domes and modules are numbered 0,1,... .
These numbers are used to identify them in the options below.

``--reboot``: reboot selected quabos.

``--loads``: load silver firmware in selected quabos

``--dome N``: select quabos in given dome

``--module N``: select quabos in given module

``--quabo ip_addr``: select quabo with given IP address

Notes:
To boot the quabos in a module,
boot quabo 0 first,
wait for it to come up, then boot quabo 1, etc.
(A quabo is up if it echoes a command packet or transmits housekeeping packets.)
This ordering is needed because of the way clock is distributed.

This might take a while, so if there are lots of modules
it should be done in parallel.

## start.py

Start/stop producing data on selected quabos, and recording it.
Options:

``--dome``, ``--module``, ``--quabo``: same as above.

``--start``: start recording data

``--stop``: stop recording data

``--status``: if recording in progress, show status (e.g. disk space left)

## Implementation notes

During observation, the data recorders may mask and unmask pixels,
from the (C++) hashpipe program.
Currently the Quabo RPC interface requires knowing the state of the Quabo.
In that case, there are 2 approaches:

* maintain the state in a file
* use a daemon that maintains state in memory

Or we could change the RPCs to eliminate the need to remember state.
