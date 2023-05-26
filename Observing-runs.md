An "observing run" records data from a set of modules
and stores it in a set of files in a "run directory" on the head node.
Each run has a name, which is the directory name.

Doing a run involves:

* Start the run using ```start.py```.
* Monitor the run using ```status.py```.
 This shows info on the run, such as the recording time left on each DAQ node.
* Stop the run using ```stop.py```.
  This "collects" the data files from the DAQ nodes,
  i.e. moves them to the run directory on the head node.

An observing run produces a "run directory" containing set of data files.
The run directory is created in ``~/data``.
The directory and file names are described [here](wiki/Data-file-names).

For your convenience, the start/stop scripts create the following symlinks
in your control/ directory:

* ``run`` is a link to the run directory
* ``img`` is a link to the first image file
* ``ph`` is a link to the first pulse-height file
* ``hk`` is a link to the file containing housekeeping data.

The script ``show_pff.py`` displays an image file (one frame at a time)
using ASCII characters.
This is useful for verifying that everything is working.
You can specify an image file name;
with no argument it displays ``img``.

## start.py details

* Set DAQ target in the quabos: tell them the IP addr of the appropriate DAQ node.
* Set DAQ mode in the quabos: tell them what data to generate.
* Distribute configuration files to the DAQ nodes.
* Create a name for the run (the directory name where its files are written); create the run directory.
* Run a program (on the head node) to collect housekeeping, GPS, White Rabbit, and other meta-data and write it to a file
  in the run directory.
* Use SSH to create a run directory on each DAQ node.
* Use SSH to start the hashpipe program on each DAQ node.

Options:

```--no_hv```: Don't turn on quabo high voltage.  For debugging (e.g. to test performance during the day).

```--no_redis```: OK if redis daemons not running

```--no_data```: set up to record, but don't start data flow or record

```--verbose```: print commands

## status.py

Show status of current recording (e.g. disk space left)

## video.py
* show image or ph data from a specific module every 1 second.

Options:  
```--module```: show data from the specific module.  
```--ph```: 1024, show data from a grouped ph data file; 256, show data from a un-grouped data file.  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;If you don't use ```--ph``` option, you will see data from image file.  
  
**Note:** If you have a VNC desktop, you can run this script directly.  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp;If you want to run the script through ssh, please use ```ssh -XY ...```to log into the headnode.  

## stop.py details

* Run a script on each DAQ node that stops the DAQ program.
* Stop the housekeeping recorder process.
* Copy all data files from the run directory
on each DAQ node to the run directory on the head node.
* Deletes the files on the DAQ nodes.

Options:

```--verbose```: print details

```--no_collect```: don't copy data files to head node

```--no_cleanup```: don't delete files from DAQ nodes

```--run X```: complete run X; collect and/or cleanup (default: read run name from 'current_run' file)
