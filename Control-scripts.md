# Observing cookbook

To do an observing run:
first, log into a [head node](wiki/Nodes-and-modules) and cd to panoseti/control.
Edit [config files](wiki/Configuration-files) as needed.

Setup:
1. Open dome; Astrograph/Nextdome????  point telescope?
1. Turn on Quabo power: ``power.py on``
1. See which quabos are present: ``get_uids.py``
1. Boot the Quabos: ``config.py --reboot``
1. Set detector voltage: ``config.py --hv_on``
1. Calibrate Maroc chips: ``config.py --maroc_config``
1. Get PH baseline: ``config.py --calibrate_ph``
1. Start daemons to send data to Redis: ``config.py --redis_daemons``

For each run (repeat as needed; edit config files as needed):

1. Start recording data: ``start.py``.
1. Show recording status: ``status.py``
1. Stop recording: ``stop.py``

Shut down:

1. Turn off Quabo power: ``power.py off``
1. Stop daemons (optional): ``config.py --stop_redis_daemons``

## Data files

An observing run produces a "run directory" containing set of data files.
The run directory is created in ``~/data``.
The directory and file names are described [here](wiki/Data-file-names).

For your convenience, the start/stop scripts create the following symlinks:

* ``run`` is a link to the run directory
* ``img`` is a link to the first image file
* ``ph`` is a link to the first pulse-height file
* ``hk`` is a link to the file containing housekeeping data.

The script ``show_pff.py`` displays an image file (one frame at a time)
using ASCII characters.
This is useful for verifying that everything is working.
You can specify an image file name;
with no argument it displays ``img``.

# Script details

## get_uids.py

Get quabo UIDs and write to quabo_uids.json.
This sees which quabos are present and working.

## config.py

This script configures Quabos.  Options:

``--show``: show list of domes/modules/quabos.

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

``--calibrate_ph``: run PH baseline calibration on quabos and write to file

``--disk_space``: show how many hours of recording time are available,
given your data configuration, on DAQ and head nodes.

## start.py

Start producing data on selected quabos, and recording it.

Options:

```--no_hv```: Don't turn on quabo high voltage.  For debugging (e.g. to test performance during the day).

```--no_redis```: OK if redis daemons not running")

```--no_data```: set up to record, but don't start data flow or record")

```--verbose```: print commands")

## status.py

Show status of current recording (e.g. disk space left)

## stop.py

Stop current recording and collect data files on head node.

Options:

```--verbose```: print details

```--no_collect```: don't copy data files to head node

```--no_cleanup```: don't delete files from DAQ nodes

```--run X```: complete run X; collect and/or cleanup (default: read run name from 'current_run' file)
