This is a proposal for a high-level interface for controlling a PanoSETI telescope.
A telescope consists of:
* One or more domes, each with one or more modules.
* One or more data recorder computers.
* A head node (which is where the control commands are run).

This is based on the Matlab-based system developed by Jerome.
The goals of the new version:

* Easy to use, even for complex configurations (lots of modules and data recorders).
* All configuration info is in JSON config files, not source code.
* Written in Python: open source, more widely known than Matlab.
* Runs on Linux, on the command line.
* Everything is scriptable as well.

## Commands
The telescope is controlled using the following commands,
typed on the command line at the head node.
The actions involve various configuration files; see below.

    start_system

Powers on the modules, makes sure everything is working.

    start_obs

Start recording data.

    status

Shows stats of data recorded so far; makes sure everything is (still) working.

    stop_obs

Stop recording data.

    stop_system

Power down the modules.

## Telescope config file

Describes telescope hardware.

    per module:
        per quabo
            IP addr, board ID, firmware version

Name: telescope_config.json

Notes:
* I suggest using JSON for config files.
It's human read/writeable, and it can be parsed from any language
with no need to write parsing code.
* This could potentially be generated automatically by some sort of discovery process.
* We need to store pointing information somewhere, either here or another config file.

## Data recording config file

Describes the set of data recorders,
and which modules each one is handling
(typically pairs from the 2 domes)

Name: daq_config.json

## Observing config file

Data acquisition parameters: which data products to record.

Name: obs_config.json

## Implementation notes

During observation, the data recorders may mask and unmask pixels,
from the (C++) hashpipe program.
Currently the Quabo RPC interface requires knowing the state of the Quabo.
In that case, there are 2 approaches:

* maintain the state in a file
* use a daemon that maintains state in memory

Or we could change the RPCs to eliminate the need to remember state.
