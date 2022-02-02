This document describes the PanoSETI data acquisition (DAQ) system.
This system provides
a high-level interface for controlling a PanoSETI observatory consisting of:
* One or more domes, each with one or more modules.
* A [set of computers](https://github.com/panoseti/panoseti/wiki/Nodes-and-modules) consisting of a "head node"
and one or more "DAQ nodes" (data recorders).

Goals of the system:

* Easy to use, even for complex configurations (e.g. lots of modules and data recorders).
 The user views the system as a single entity, and doesn't have to know about its distributed nature.
* Allow concurrent use of an observatory by multiple users.
* All configuration info is in [JSON config files](wiki:Configuration-files), not source code.
* Written in Python (open source, more widely used than Matlab).
* Runs on Linux, on the command line.  No need for virtual desktops.
* Everything is scriptable, even the top-level commands.
 At first, observing sessions will be managed by a human (see below).
 But at some point, we might want to completely automate the process.

# An observing session

An "observing session" is one night of observing.
A user manages a session by logging in to a head node and typing commands.
A session has three phases:

## Start session

* Check weather conditions, open dome.
* Power up the quabos.
* Boot the quabos.
* Calibrate the quabos.
* Distribute software to the DAQ nodes.

This uses the scripts **power.py** and **config.py**.

## Do recording runs

A session may include many recording runs.
The user may change configuration files (e.g. what type of data is recorded)
between runs.

## End session

* Power off the quabos with **power.py**.
* Possibly copy data files to off-site storage.

# A recording run

A "recording run" records data from a set of quabos
and stores it in a set of files in a directory on the head node.
Each run has a name, which is the directory name.

Doing a run involves:

* Start the recording run using **start.py**.
* Monitor the run using **status.py**.
 This shows the recording time left on each DAQ node, and so on.
* Stop the run using **stop.py**.
  This "collects" the data files from the DAQ nodes,
  i.e. moves them to the run directory on the head node.

# Under the hood

**start.py** does the following steps:

* Set DAQ target in the quabos: tell them the IP addr of the appropriate data recorder.
* Set DAQ mode in the quabos: tell them what data to generate.
* Distribute configuration files to the DAQ nodes.
* Create a name for the run (the directory name where its files are written); create the directory.
* Run a program (on the head node) to collect housekeeping, GPS, White Rabbit, and other meta-data and write it to a file
  in the output directory.
* Use SSH to create the run directory on each DAQ node.
* Use SSH to run a script on each DAQ node that starts the hashpipe program.

**stop.py** uses SSH to run a script on each DAQ node that stops the DAQ program.
It stops the housekeeping recorder process.
It then copies all data files from the run directory
on each DAQ node to the run directory on the head node.
It optionally deletes the files on the DAQ nodes.

# Possible graphical interfaces

It would be possible to make:

* A web-based interface for doing configuration, and starting/stopping runs.
* A web-based interface for showing the status of a run in progress,
 and graphically displaying some of its data.
 This would involve copying all or part of data files
from each DAQ node, and then showing pictures of data.
For this purpose, it would be desirable for the head node to be accessible from the outside Internet.