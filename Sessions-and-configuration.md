To start an observing session, make sure your
[config files](wiki/Configuration-files) are correct.
Make sure the sky is clear at the observatory.
Then
```
session_start.py
```

This does the following:

1. Open dome shutters (not currently implemented).
1. Turn on Quabo power: ``power.py on``
1. See which quabos are present: ``get_uids.py``
1. Boot the Quabos: ``config.py --reboot``
1. Set detector voltage: ``config.py --hv_on``
1. Calibrate Maroc chips: ``config.py --maroc_config``
1. Set trigger mask and goe mask: ``config.py --mask_config``
1. Get PH baseline: ``config.py --calibrate_ph``
1. Start daemons to send metadata to Redis: ``config.py --redis_daemons``
1. Copy software to DAQ nodes: ``config.py --init_daq_nodes``

To end a session:
```
session_stop.py
```
This does:

1. Turn off Quabo power: ``power.py off``
1. Stop daemons: ``config.py --stop_redis_daemons``
1. Close dome shutters (not currently implemented)

If you're doing debugging during the day, use

```
session_start.py --no_hv
```
This doesn't turn high voltage on.

# Script details

In some cases you may need to do the above steps manually.
Script details:

## power.py

[Details](wiki/Controlling-quabo-power).

## get_uids.py

Get quabo UIDs and write to quabo_uids.json.
Sees which quabos are working (pingable).

## config.py

Multi-purpose script.  Options:

``--show``: show list of domes/modules/quabos.

``--reboot``: reboot quabos.

``--loads``: load silver firmware in quabos

``--ping``: ping quabos

``--init_daq_nodes``: copy current software to DAQ nodes.

``--hk_dest``: direct housekeeping packets to this node

``--redis_daemons``: start the daemons that write GPS, WR, and HK data to Redis

``--stop_redis_daemons``: stop the above daemons

``--hv_on``: enable detectors; set their high voltage to the per-chip value specified by Hamamatsu.

``--hv_off``: set detector high voltage to zero.  Should do this when not observing.

``--maroc_config`` set the MAROC parameters (DAC1, per-pixel gain) to the values in
the quabo calibration files.

``--mask_config`` set the trigger mask and goe mask parameters.

``--calibrate_ph``: run PH baseline calibration on quabos and write to file

``--disk_space``: show how many hours of recording time are available,
given your data configuration, on DAQ and head nodes.
