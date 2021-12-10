
## Commands

To do an observing run:

Setup:
1. Turn on Quabo power: ``power.py on``
1. See which quabos are there: ``get_uids.py``
1. Boot the Quabos: ``config.py --reboot``.

For each run (repeat as needed; edit config files as needed):

1. Start recording data: ``start.py``.
1. Show recording status: ``status.py``
1. Stop recording: ``stop.py``

Shut down:

1. Turn off Quabo power: ``power.py off``

## get_uids.py

Get quabo UIDs and write to quabo_uids.json.
This sees which quabos are present and working.

## config.py

This script configures Quabos.  Options:

``--show``: show list of domes/modules/quabos.  Domes and modules are numbered 0,1,... .
These numbers are used to identify them in the options below.

``--reboot``: reboot quabos.

``--loads``: load silver firmware in quabos

## start.py

Start producing data on selected quabos, and recording it.

Options:

--no_record    set up for recording, but don't record (for Hashpipe debugging)

## status.py

Show status of current recording (e.g. disk space left)

## stop.py

Stop current recording and collect data files on head node.

## Implementation notes

During observation, the data recorders may mask and unmask pixels,
from the (C++) hashpipe program.
Currently the Quabo RPC interface requires knowing the state of the Quabo.
In that case, there are 2 approaches:

* maintain the state in a file
* use a daemon that maintains state in memory

Or we could change the RPCs to eliminate the need to remember state.
