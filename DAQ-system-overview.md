This document describes the PanoSETI data acquisition (DAQ) system.
This system provides
a high-level interface for controlling a PanoSETI observatory consisting of:
* One or more domes, each with one or more modules.
* A [set of computers](https://github.com/panoseti/panoseti/wiki/Nodes-and-modules) consisting of a "head node"
and one or more "DAQ nodes" (data recorders).

Goals of the system:

* Easy to use, even for complex configurations (e.g. lots of modules and data recorders).
 You view the system as a single entity, and don't have to know about its distributed nature.
* Allow concurrent use of an observatory by multiple users.
* All configuration info is in [JSON config files](wiki:Configuration-files), not source code.
* Written in Python (open source, widely used).
* Runs on Linux, on the command line.  No need for virtual desktops.
* Everything is scriptable, even the top-level commands.
 At first, observing sessions will be managed by a human (see below).
 But at some point, we might want to completely automate the process.

# An observing session

An "observing session" is one night of observing.
A user manages a session by logging in to a head node and typing commands.
A session has three phases:

## Start session

* Check weather conditions, open dome(s).
* Power up, boot, and calibrate the quabos.
* Distribute software to the DAQ nodes.

This uses the scripts **power.py** and **config.py**.

## Do recording runs

A session may include many recording runs.
The user may change configuration files (e.g. what type of data is recorded)
between runs.

## End session

* Power off the quabos with **power.py**.
* Possibly copy data files to off-site storage.


