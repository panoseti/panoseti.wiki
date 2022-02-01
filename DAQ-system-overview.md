This document describes the new PanoSETI data acquisition (DAQ) system.
This system provides
a high-level interface for controlling a PanoSETI observatory consisting of:
* One or more domes, each with one or more modules.
* A [set of computers](wiki/DAQ-architecture) consisting of a head node
and one or more DAQ nodes (data recorders).

This system is evolved from the Matlab-based system developed by Jerome.
Goals of the new system:

* Easy to use, even for complex configurations (e.g. lots of modules and data recorders).
* All configuration info is in [JSON config files](wiki:Configuration-files), not source code.
* Written in Python (open source, more widely used than Matlab).
* Runs on Linux, on the command line.  No need for virtual desktops.
* Everything is scriptable (even the top-level commands).

# Directory structure

Clone the PanoSETI repo (this repo) on the head node.
cd into the **control** directory.
Run all scripts from there.
The files for observation runs will be stored in directories
within control/data:

    panoseti/
        control/
            data/
                obs=lick,start=2021-12-09T19:30:10,run_type=science/
                    (data files)
                obs=lick,start=2021-12-09T21:35:10,run_type=science/
                ...

# Anatomy of a recording run

A recording run has four parts: prepare, start, monitor, stop, and collect.
All scripts are run on the head node.

## Prepare

To prepare for a run:
* Power up the quabos if needed.
* Boot quabos if needed.
* Distribute current hashpipe code to the DAQ nodes.

This uses **power.py**, **config.py**.
Typically it needs to be done at the start of the evening.

## Start

A run is started using **start.py**.
These does the following steps:

* Set DAQ target in the quabos: tell them the IP addr of the appropriate data recorder.
* Set DAQ mode in the quabos: tell them what data to generate.
* Distribute configuration files to the DAQ nodes.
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

To stop a run, run **stop_daq.py**.

* Use SSH to run a script **stop_daq_aux.py** on each DAQ node that stops the DAQ program
 (by sending it a signal, and waiting for it to exit).
* Stop the housekeeping recorder process.

## Collect

The script **collect.py** copies all data files from the run directory
on each DAQ node to the run directory on the head node.
It optionally deletes the files on the DAQ nodes.
