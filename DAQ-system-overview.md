This document summarizes the proposed design the data acquisition (DAQ) system.
This system provides a high-level interface for controlling a PanoSETI telescope.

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
