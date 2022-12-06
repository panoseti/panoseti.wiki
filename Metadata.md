## Metadata

Metadata includes:

* "Housekeeping data" send by quabos.  This includes various voltage levels and temperatures.
* Messages from the GPS receiver, including lat/long/altitude (I'm not sure why we store these; they don't change).
* Web power supply status
* White Rabbit switch status

During a session, each of these is captured by a daemon
and stored in a Redis database
(this database stores the current value of each source, not a history).

A script periodically reads data from Redis and transfers it to
a time-series database, InfluxDB, from which it can be viewed using Grafana.

When a recording run is in progress, a script reads data from Redis
and writes it to a PFF file which is part of the run's output.

![Meta data flow](https://github.com/panoseti/panoseti/blob/master/doc/metadata.png?raw=true)

## Redis structure

Housekeeping data is started as a hashset (HSET),
allowing multiple key value assignments to a specific key.
For example, quabo housekeeping data is stored in the HSET QUABO_quabo ID,
with the key value pairs for packet number, voltages, current, and acquisition mode.
