This document describes the PanoSETI data acquisition (DAQ) system.
This system provides
a high-level interface for controlling a PanoSETI observatory.
An observatory consists of:
* One or more domes, each with one or more modules.
* A [set of computers](https://github.com/panoseti/panoseti/wiki/Nodes-and-modules) consisting of a "head node"
and one or more "DAQ nodes" (data recorders).

Goals of the system:

* Easy to use, even for complex configurations (e.g. lots of modules and DAQ nodes).
 You (mostly) view the system as a single entity, and don't have to know about its distributed nature.
* All configuration info is in [JSON config files](wiki:Configuration-files), not source code.
* Written in Python (open source, widely used).
* Runs on Linux, on the command line.  No need for virtual desktops.
* Everything is scriptable, even the top-level commands.
 Everything can be automated.

# Observing sessions and runs

An "observing session" is typically one night of observing.
The user logs onto the head node via ssh and types commands.
A session begins by running ```session_start.py```, which opens the dome shutters and powers on and configures the modules.
It ends by running ```session_stop.py```, which powers off the modules and closes the dome shutters.

An "observing run" is a period of data recording.
```start.py``` and ```stop.py``` start and stop an observing run.
A session may include several observing runs.
The user may change configuration files (e.g. what type of data is recorded)
between runs, but not during a run.

A typical session is like this:

* check weather conditions
* log in to the head node
* check disk space; edit config files as needed

Then (on the the head node):
```
session_start.py
start.py
   ... wait for a while
stop.py
   ... possibly edit config files and do more runs
session_stop.py
```

You can also arrange to record a fixed amount of time, the automatically end the run and session:
```
session_start.py
start.py --nsecs 7200 --end_session
```

In this case the recording will automatically be stopped after 2 hours,
and then the session will be ended.
You can go to sleep after starting the run.

# Software overview
<img width="100%" height="auto" alt="DAS" src="https://github.com/user-attachments/assets/04db2645-9e16-4bfa-9b9d-92b9fcd62305" />

![Software structure](https://github.com/panoseti/panoseti/blob/master/doc/software.png?raw=true)