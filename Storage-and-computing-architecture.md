A proposal for the overall computing/storage structure of PanoSETI:

There may be one or more observatories (Lick, Palomar).
Each has a head node where data
(the results of recent observation runs)
is stored.

The computers at observatories are considered unreliable -
they may go up and down, or their Internet connection may fail.
They have limited storage - perhaps enough for a week of observing,
but not years.

There are one or more "central servers", which
* are located in data centers, and are considered reliable;
* have enough storage to archive all data from one or more observatories.

Each central server provides a web interface where archived data can be browsed.
Scientists can develop and run analysis programs on the main servers.

## Copying data to central servers

TBD.  Bandwidth?  Sneakernet?