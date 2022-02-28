## Definition of "a run in progress"

A run is in progress if there's a file "current_run"
in the data dir on the head node.

start.py complains and exists if this already exists;
otherwise it tries to everything, then creates it.

stop.py: if there's a run in progess, terminate it normally:
collect its data, create a file "completed" in the run dir.
Delete "current_run".

## Recording activities

A run involves "recording activities" on distributed nodes.
There are two kinds of "recording activities":

* recording HK data (store_redis_data.py on the head node)
* a hashpipe process

Normally, start.py starts these activities,
and stop.py stops them.
So there at most one instance of the activity -
e.g. at most one hashpipe process on a host.

But it's possible a recording activity could be active
even after stop.py has been called,
perhaps because stop.py failed for some reason partway through

It would be bad if more than one instance of a recording activity
was active at the same time -
for example, you wouldn't want two hashpipe processes running at once.
So we want to prevent this from happening.

Here's how we prevent this:

start.py:

    fail if some recording activity was already active
    (possibly leaving some recording activities active)
    in particular:
        local: fail if HK record running
        start_daq.py: fail if an instance of hashpipe already running
    tell user:
        you or someone else may have a run active

stop.py: (in addition to the above)

    if there is no run in progress:
        kill HK recording
        kill all hashpipes on DAQ nodes
            stop_daq.py:
                if no current run, kill all hashpipe processes
status.py:

    if no run in progress:
        show status of recording activities
            (use status_daq.py for remote nodes)

So for the end user:

* if your start.py fails because something already active,
    just do stop.py and try again.

* if you want to make sure your start.py won't fail for this reason,
    do "status.py".  If it shows something active, do stop.py
    (or just do stop.py)

## Conflict between users

How to deal with multiple people using a single observatory?
Users could issue start/stop commands from different head nodes
(e.g. multiple nodes configured to be a head node)

for starters:
start/stop commands: make sure they're being run on the head node
specified in obs_config.json

If someone is doing a run,
other start.py commands will fail because of the above.
Tell the user: it's possible that someone else is
using the observatory.
If this is possible, please check for this before doing stop.py

Note: it a user runs stop.py, it stop recording any other user's run

## Keeping track of quabo state

During observation, the data recorders may mask and unmask pixels,
from the (C++) hashpipe program.
Currently the Quabo RPC interface requires knowing the state of the Quabo.
In that case, there are 2 approaches:

* maintain the state in a file
* use a daemon that maintains state in memory

Or we could change the RPCs to eliminate the need to remember state.

## Meta-data flow
![Meta data flow](https://github.com/panoseti/panoseti/blob/master/doc/meta_data.png?raw=true)
