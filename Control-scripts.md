
## Commands

To do an observing run:

Setup:
1. Turn on Quabo power: ``power.py on``
1. See which quabos are there: ``get_uids.py``
1. Boot the Quabos: ``config.py --reboot``.
1. Direct housekeeping packets: ``config.py --hk_dest``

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

``--ping``: ping quabos

``--init_daq_nodes``: copy current software to DAQ nodes.

``--hk_dest``: direct housekeeping packets to this node

``--redis_daemons``: start the daemons that write GPS, WR, and HK data to Redis

``--stop_redis_daemons``: stop the above daemons

``--hv_on``: enable detectors; set their high voltage to the per-chip value specified by Hamamatsu.

``--hv_off``: set detector high voltage to zero.  Should do this when not observing.

``--maroc_config`` set the MAROC parameters (DAC1, per-pixel gain) to the values in
the quabo calibration files.

## start.py

Start producing data on selected quabos, and recording it.

Options:

--no_record    set up for recording, but don't record (for Hashpipe debugging)

## status.py

Show status of current recording (e.g. disk space left)

## stop.py

Stop current recording and collect data files on head node.