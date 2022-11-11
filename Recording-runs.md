For each run (repeat as needed; edit config files as needed):

1. Start recording data: ``start.py``.
1. Show recording status: ``status.py``
1. Stop recording: ``stop.py``

# A recording run

A "recording run" records data from a set of quabos
and stores it in a set of files in a "run directory" on the head node.
Each run has a name, which is the directory name.

Doing a run involves:

* Start the recording run using **start.py**.
* Monitor the run using **status.py**.
 This shows info on the run, such as the recording time left on each DAQ node.
* Stop the run using **stop.py**.
  This "collects" the data files from the DAQ nodes,
  i.e. moves them to the run directory on the head node.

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
# Under the hood

**start.py** does the following steps:

* Set DAQ target in the quabos: tell them the IP addr of the appropriate DAQ node.
* Set DAQ mode in the quabos: tell them what data to generate.
* Distribute configuration files to the DAQ nodes.
* Create a name for the run (the directory name where its files are written); create the run directory.
* Run a program (on the head node) to collect housekeeping, GPS, White Rabbit, and other meta-data and write it to a file
  in the run directory.
* Use SSH to create a run directory on each DAQ node.
* Use SSH to start the hashpipe program on each DAQ node.

**stop.py** uses SSH to run a script on each DAQ node that stops the DAQ program.
It stops the housekeeping recorder process.
It then copies all data files from the run directory
on each DAQ node to the run directory on the head node.
It optionally deletes the files on the DAQ nodes.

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
