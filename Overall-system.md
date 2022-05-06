A proposal for the overall computing/storage structure of PanoSETI:

There are one or more observatories (Lick, Palomar).
Each has a head node where data
(the results of recent observation runs)
is stored in a data/ directory.

The computers at observatories are considered unreliable -
they may go up and down, or their Internet connection may fail.
They have limited storage - enough for a few days of observing,
but not years.

There are one or more "main servers", which
* are located in data centers, and are considered reliable;
* have enough storage to hold the archive of data from all observatories.
* are accessible via HTTPS on the Internet, and have Apache.

The main servers are where scientists analyze and visualize PanoSETI data.
Each one provides a web interface where all data can be browsed.
Scientists can develop and run their own analysis programs on the servers.

## Copying data to main servers

Currently Lick is the only observatory.
A machine at UCB - centurion.ssl.berkeley.edu -
is acting as a prototype main server.

To copy data from Lick to centurion:
on the Lick gateway (panosetigraph@128.114.176.40) run

    rsync -avz panoseti@192.168.1.100:data  .

Then, on centurion, run

    rsync -av panosetigraph@128.114.176.40:data .

TODO: automate this process

## Processing data

The web interface requires that data be processed to generate
various derived files (histograms, pulse results, etc.).
To do this, run

    analysis/pulse.py
    analysis/write-images.py

on the main server.

TODO: automate this, and only process new files.
