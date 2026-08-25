The PanoSETI data acquisition system uses several configuration files:

* [Observatory config](#observatory-config-obs_configjson)
* [DAQ config](#daq-config-daq_configjson)
* [Data products](#data-products-data_configjson)
* [Network config](#network-config-network_configjson)
* [Daemon config](#daemon-config-daemon_configjson)
* [Firmware config](#firmware-config-firmware_configjson)
* [Quabo UIDs](#quabo-uids-quabo_uidsjson)
* [Quabo Info](#quabo-info-quabo_infojson)
* [Detector info](#detector-info-detector_infojson)
* [Quabo calibration](#quabo-calibration-quabo_calibrationjson)
* [Pointing](#pointing-pointingjson)

When you do observing, you'll need to make your own instances of some of
these files.
We recommend that you use Github to keep track of them.

* Give your config files names like "daq_config_lick_david_2.json".
 Add these files to the repo and commit them regularly.
* As you work, make symbolic links to the config files you're using.
 For example, link "daq_config.json" to "daq_config_lick_david_2.json":
```
ln -s daq_config_lick_2nodes.json daq_config.json
```

## Observatory config (obs_config.json)

This has general info about the observatory,
and describes the domes and modules you are going to use
(this can be a subset of the actual hardware).
You'll need to update it when something changes
(telescope is added, mobo is swapped, etc.).

Example:
```
{
    "name": "Lick",
    "comment": "Example config file",
    "wps": {
        "url": "http://admin:1234@192.168.0.100",
        "quabo_socket": 4
    },
    "wps1": {
        "url": "http://admin:1234@192.168.0.101",
        "quabo_socket": 4
    },
    "wr_ip_addr": "192.168.1.254",
    "dome_controller_ip_addr", "192.1.2.3",
    "gps_port": "/dev/ttyUSB0",
    "domes": [
        {
            "obslat": 37.3425,              // latitude in degrees, -90..90
            "obslon": -121.63777,           // longitude in degrees, -180..180
            "obsalt": 1283,                 // altitude in meters relative to WGS84 ellipsoid
            "name": "astrograph",
            "modules": [
                {
                    "mobo_serialno": "M11",
                    "quabo_version": "qfp",
                    "ip_addr": "192.168.3.248",
                    "ups": "ups1",
                    "timing_mode": "gnss",
                    "azimuth": 77,          // degrees, 0.360 (N is 0, E is 90, etc)
                    "elevation": 77,        // degrees, -90..90
                    "position_angle": 77    // the orientation of the astronomical instr/image on the plane of the sky, measured in degrees from North to East.
                },
                ...
            ]
        },
        {
            "obslat": 37.339166,
            "obslon": -121.64416,
            "obsalt": 1239,
            "name": "barnard",
            "modules": [
                {
                    "mobo_serialno": "M12",
                    "quabo_version": "qfp",
                    "ip_addr": "192.168.0.4",
                    "ups": "ups",
                    "azimuth": 77,
                    "elevation": 77,
                    "position_angle": 77
                },
                ...
            ]
        }
    ]
}
```

**quabo_version** is either 'qfp' (for the old quabo hardware version)
or 'bga' (for the new version).
If the module has a mixture you the two, use an array, e.g.:

    "quabo_version": ["qfp", "qfp", "bga", "qfp"],

**wr_ip_addr**: IP address of the White Rabbit receiver.
Optional: default is '192.168.1.254'.

**dome_controller_ip_addr**: the IP address of the dome control computer.

**gps_port**: serial port path of the GPS receiver.
Optional: default '/dev/ttyUSB0'.

**azimuth** and **elevation** are present only if the telescope has a fixed mount.

**wps**: the name of the Web power switch to which the module's quabos are connected.  Default 'wps'.  

**timing_mode**: Set the timing mode for the system. The options are "wr" or "gnss".  
If this is not set, "wr" will be used by default.  

The repo has config files for current sites
(obs_config_lick.json, obs_config_ucb.json).
At a given site, make a symbolic link 'obs_config.json' to the appropriate file.

## DAQ config (daq_config.json)

This describes the set of DAQ nodes at an observatory,
and the range of modules that each one should handle.
Currently the hashpipe program doesn't do coincidence checking.
If in the future it does, each DAQ node should handle corresponding modules from all domes.

Example:
```
{
    "head_node_data_dir": "/home/user/data",
    "head_node_ip_addr":  "128.114.176.40",
    "head_node_container": false,
    "daq_nodes": [
        {
            "username": "panoseti",
            "data_dir": "/home/panoseti/data",
            "ip_addr": "192.168.3.100",
            "module_ids": "0-127",
            "bindhost": "eth0",
            "docker_context": "pseti-daq-ucb1"
        },
        {
            "username": "panoseti",
            "data_dir": "/home/panoseti/data",
            "ip_addr": "192.168.3.101"
            "module_ids": "128-255"
        },
        ...
    ],
}
```
* **head_node_data_dir**: data directory for data storage on head node.
* **head_node_ip_addr**: ip address of the head node.
* **head_node_container**: if it's true, it means we implement the head node in a container, so we will skip the IP check for it.
* **daq_nodes**:
  * **ip_addr**: the IP address of the node.
  * **modules**: the range of modules that this node should handle.
  * **username**: the account on the node to use.
  * **data_dir**: the directory in which to store files.
  * **bindhost**: the argument for the BINDHOST=x command passed to hashpipe.  
Optional; default is "0.0.0.0" but some nodes require "eno1".
  * **docker_context**: the Docker Context string used to deploy containers to this remote node (e.g. `pseti-daq-daq01`). Used by `pseti admin deploy` and `pseti test hw`.
  
**Note:** If the head node and the daq node are the same machine, the `head_node_data_dir` and the `data_dir` has to be the same.  

The repository contains files for various sites (e.g. daq_config_ucb.json).
At a given site, make a symbolic link from 'daq_config.json' to the appropriate file.

## Data products (data_config.json)

Describes the set of data products to record.
This affects both firmware (the Quabo data acquisition mode)
and what's done in software on the data recorders.

Example:
```
{
    "run_type": "engineering",
    "detector_overvoltage": 3,
    "gain": 60,
    "image": {
        "integration_time_usec": 20,
        "pe_threshold": 3,
        "quabo_sample_size": 8,
        "nsum": 64,
        "quabo_num": 0    // omit for all 4
    },
    "pulse_height": {
        "pe_threshold": 3，
        "any_trigger": {
            "group_ph_frames": 0
        },
        "two_pixel_trigger": 0,
        "three_pixel_trigger": 0
    },
    "long_pulse": {
        "octaves": 16,
        "threshold_sigma": [
             x,x,x     // per octave
        ]
    },
   "max_file_size_mb": 1000,
   "flash_params": {
        "rate": 3,
        "level": 12,
        "width": 5
    },
   "stim_params":{
        "rate": 2,
        "level": 255,
        "mask": [1,1,1,1]
    },
    "image_8bit": {
        "integration_time_usec": 5000,
        "pe_threshold": 3.5,
        "quabo_sample_size": 8
    },
    "pulse_height_uhe": {
        "pe_threshold": 4.5,
        "any_trigger": {
            "group_ph_frames": 1
        },
        "two_pixel_trigger": 1,
        "three_pixel_trigger": 0
    },
    "interleave": {
        "enable": true,
        "states": [
            {
                "state_name": "uhe-science-2pix-ph1024",
                "duration_seconds": 58.0,
                "movie_mode_config": null,
                "pulse_height_mode_config": "pulse_height_uhe"
            },
            {
                "state_name": "astrometry-dual-mode",
                "duration_seconds": 2.0,
                "movie_mode_config": "image_8bit",
                "pulse_height_mode_config": "pulse_height"
            }
        ]
    }
}

```
All elements are optional.
* **detector_overvoltage**: over voltage used for the observation. For now, we only have calibration data for 2V and 3V.
* **image**: enable image mode
    * integration_time_usec: must be a multiple of 10??  Must divide 1000000.
    * **nsum**: sum this many images per output frame
* **pulse_height**: enable pulse height mode
    * any_trigger: enable anytrig mode
        * group_ph_frames: if it's set to 1, hashpipe will group 4 packets from 4 quabos.
    * two_pixel_trigger: if it's set to 1, 2 pixel trigger mode will be enabled.
    * three_pixel_trigger: if it's set to 1, 3 pixel trigger mode will be enabled. 
* **run_type**: **science**, **engineering**, or **calibration**.
* **max_file_size_mb**: start a new output file when this size is exceeded.
* **flash_params**: LED flasher parameters. See [Quabo packet interface](Quabo-packet-interface).  
  * rate: a 3-bit value controlling the rate of flashes from the Mobo LED:
    ```
      0 1PPS (sync’ed to the internal 1PPS)
      1 95 Hz
      2 191 Hz
      3 381 Hz
      4 763 Hz
      5 1526 Hz
      6 3052 Hz
      7 6104 Hz
    ```
  * level(0-31): it controls the level of the DC supply to the pulser, 0 to 10v in 312mv steps

  * width(0-15): it controls the width of the pulse driving the LED, 1.5 to 24 ns in 1.5ns steps

* **stim_params**: enable STIM pulses. See [Quabo packet interface](Quabo-packet-interface).  

  * rate: it can be set from 0 to 7, to vary the rate from 190 to 24,400 Hz;

  * level: it is an 8-bit value that sets the amplitude of the stim pulse. 255 corresponds to a 3.3v step, and each channel has a Ctest input capacitor of 2pF, so full-scale is nominally 6.6pC of charge, or 40M e-. Given the nominal 1.7 Me- gain of the SiPMs, this is about 23 pe.

  * mask: if it's set to 1, it means we will enable STIM pulse for the specific quabo by setting the related CTESTX_x to 1.
* **interleave**: Contains the schedule for mode switching. (Overrides the initial config during the interleaving loop). See these docs for more details about this feature: [Interleaving Observing Mode](https://github.com/panoseti/panoseti/wiki/Interleaving-Observing-Mode-and-Configuration-Validation).
  * **enable**: `true` or `false`. If `false` or missing, interleaving is completely ignored, and the system uses only the default `image` and `pulse_height` configs (implicit id=0).
  * **states**: A list of state definition objects indicating the switching order. The script will loop through this array infinitely.
    * **state_name**: A descriptive string for logging (e.g., "dual-mode-img8-ph1024").
    * **duration_seconds**: Minimum time in seconds to stay in this mode before executing the next switch.
    * **movie_mode_config**: The string key of the image mode to use (e.g., `"image_8bit"` or `"image"`). Set to `null` to disable image mode for this state.
    * **pulse_height_mode_config**: The string key of the pulse height mode to use (e.g., `"pulse_height_2pix-ph1024"` or `"pulse_height"`). Set to `null` to disable pulse height mode for this state.



## Network config (network_config.json)

This config file describes the network configuration of the DAQ system.  
If tells if we use `port forwarding` for the telescopes and daq nodes.  

Example:
```
{
    "headnode":
        {
            "grpc_port": 50051
        },
    "modules": [
        {
            "ip_addr": "192.168.3.248",
            "port_forwarding": {
                "status": true,
                "gw_ip": "192.168.88.152",
                "reboot_port": [
                    69,
                    60004,
                    60005,
                    60006
                ],
                "cmd_port": [
                    60000,
                    60001,
                    60002,
                    60003
                ]
            }
        }
    ],
    "daq_nodes": [
        {
            "ip_addr": "192.168.3.83",
            "grpc_port": 50051,
            "port_forwarding": {
                "status": true,
                "gw_ip": "192.168.88.152",
                "port": 22
            }
        }
    ]
}
```

* **headnode**: the headnode network config.
    * grpc_port: the port number used for gRPC server running on the head node. (If not set, the value will fall back to `HEADNODE_GRPC_PORT`.)
* **modules**: which modules will use port forwarding.
    * ip_addr: The IP address of Quabo0 in the telescope; (We don't need to specify the IP address of other 3 Quabos)
    * port_forwarding: the port forwarding configuration for this telescope.
        * status: if it's `true`, we will use port forwarding for this telescope; if it's `false`, we won't use port forwarding here;
        * gw_ip: gateway IP for port forwarding;
        * reboot_port: 4 ports for rebooting Quabos;
        * cmd_port: 4 ports for commands.
* **daq_nodes**: which daq nodes will use port forwarding.
    * ip_addr: The internal IP address of the daq node;
    * grpc_port: the port number used for gRPC server running on the daq node, if port forwarding is not used; (If not set, the value will fall back to `DAQNODE_GRPC_PORT`)
    * port_forwarding: the port forwarding configuration for this telescope.
        * status: if it's `true`, we will use port forwarding for this telescope; if it's `false`, we won't use port forwarding here;
        * gw_ip: gateway IP for port forwarding;
        * port: the port number for port forwarding for the daq node.

If port_forwarding is not used, a network configuration file like this is necessary:

```
{
    "modules": [
    ],
    "daq_nodes": [
    ]
}
```
## Daemon config (daemon_config.json)

This config file defines which daemon scripts in `daemons` directory will be running in the background.  
**All of the daemons scripts in the `daemons` directory should be named as `casper_xx.py`, except `storeInfluxDB.py`.**
```
{
    "daemons": {
        "hk": true,
        "gps": false,
        "power": true,
        "wr": true
    }
}
```
If `hk` is set to `true`, it means `capture_hk.py` will be running;  
if `gps` is set to `false`, it means `capture_gps.py` won't be running.

## Firmware config (firmware_config.json)

This config file defines which silver firmware in the `firmware` directory will be used, when running `config.py --loads`.
```
{
    "qfp": "quabo_0206_2846D1AE.bin",
    "bga": "quabo_0207_28514055.bin"
}
```

`qfp` key defines the firmware used on the QFP version of Quabo;  
`bga` key defines the firmware used on the BGA version of Quabo.

## Quabo UIDs (quabo_uids.json)

The UIDs of the Quabos in an observatory.
Generated by running

    get_uids.py

Example:
```
{
    "domes": [
        {
            "modules": [
                {
                    "quabos": [
                        {
                            "uid": "xxx"
                        },
                        {
                            "uid": "xxx"
                        },
                        {
                            "uid": "xxx"
                        },
                        {
                            "uid": "xxx"
                        }
                    ]
                },
                ...
            ]
        },
        ...
    ]
}
```

There will always be 4 UIDs per module;
an empty UID means that quabo is missing or not working.

## Quabo info (quabo_info.json)

Info about all existing Quabos.
Independent of observatory.
Updated manually as new Quabos are received.
 
Example:
```
[
    {
        "uid": "xxx",
        "serialno": "xxx",
        "board_version": "x",
        "detector_serialno": [
            "xx",
            "xx",
            "xx",
            "xx
        ]
    },
    ...
]
```

## Detector info (detector_info.json)

Info (supplied by Hamamatsu)
about all existing detector chips.
Independent of observatory.
Updated manually as new chips are received.

Example:
```
[
    {
        "serialno": "xx",
        "operating_voltage": 77
    },
    ... one for each chip
]
```

## Quabo calibration (quabo_calib_UID.json)

Calibration data about the quabos at a particular observatory.
Generated by a program, run periodically (perhaps daily).
There is one file per quabo;
they are stored in a directory '''quabo_calibration/''';
the filename includes the quabo UID.

Example:
```
"pixel_gain_delta": [
    -0.1, -0.03,  [256 numbers}
],
"quadrants": [
    {
        "detserial": "ser#",
        "a": 0.2,
        "b": 166.8,
        "n": 12,
        "m": 0.08
    }
    ... 3 other quadrants
]
```

**pixel_gain_delta**: per-pixel gain adjustment in Maroc config

**a, b**: determine DAC 1 value = int(a(gain * PE_level) +b)  (from data_config.json)

(used for quabo config)

**n, m**: ADC = m * gain * PE_level + n

## Pointing (pointing.json)

(Proposal)

If the observatory's telescopes are on movable mounts,
an observing run's pointing trajector is specified in the following config file:

```
    "domes": [
        {
            "modules": [
                {
                     "start_ra": 100,
                     "start_dec": 35,
                     or
                     "start_alt": 50,
                     "start_az": 50

                     "track": 1
                },
                ... other modules
            ]
        }
        ... other domes
    ]
```
The order of domes and modules is that of obs_config.json.
The starting position is given as either RA/dec or alt/azimuth.
**track** is 1 if the telescope should track; the default is 0.
