## Detector info files

The files supplied by Hamamatsu with each detector chip.

TO BE COMPLETED.

## 
## Observatory config file

This describes the telescope's domes, modules, and quabos.

Example:
```
{
    "domes": [
        {
            "name": "north",
            "modules": [
                {
                    "id": "M11",
                    "quabos": [
                        {
                            "ip_addr": "128.1.2.3",
                            "board_id": "0"
                        },
                        {
                            "ip_addr": "128.1.2.4",
                            "board_id": "1"
                        }
                    ]
                },
                {
                    "id": "M12",
                    "quabos": [
                        {
                            "ip_addr": "128.1.2.5",
                            "board_id": "2"
                        },
                        {
                            "ip_addr": "128.1.2.6",
                            "board_id": "3"
                        }
                    ]
                }
            ]
        },
        {
            "name": "south",
            "modules": [
                {
                    "id": "M13",
                    "quabos": [
                        {
                            "ip_addr": "128.1.2.7",
                            "board_id": "4"
                        },
                        {
                            "ip_addr": "128.1.2.8",
                            "board_id": "5"
                        }
                    ]
                },
                {
                    "id": "M14",
                    "quabos": [
                        {
                            "ip_addr": "128.1.2.9",
                            "board_id": "6"
                        },
                        {
                            "ip_addr": "128.1.2.10",
                            "board_id": "7"
                        }
                    ]
                }
            ]
        }

    ]
}
```
Note:
We need to store pointing info somewhere
(i.e. the RA/dec of each pixel).

## Data recorder config file
This describes the set of data recorder computers,
and the range of modules that each one should handle.
If there are multiple domes,
the data recorder will handle those modules from all domes.

Example:
```
{
    "data_recorders": [
        {
            "ip_addr": "128.1.1.1.1",
            "modules": "0-15"
        },
        {
            "ip_addr": "128.1.1.1.2"
            "modules": "16-31"
        },
        {
            "ip_addr": "128.1.1.1.3"
            "modules": "32-47"
        }
    ],
}
```

## Data products config file

Describes the set of data products to record.
This affects both firmware (the Quabo data acquisition mode)
and what's done in software on the data recorders.

Example:
```
{
    "image": {
        "frames_per_second": 50000,
        "bits_per_pixel": 16
    },
    "pulse_height": {
    },
    "soft_pulse": {
        "octaves": 16,
        "threshold_sigma": 3
    }
}

```

## Miscellaneous config file

This describes anything not covered by the above.

Example:
```
{
    "ups": {
        "url": "http://admin:1234@192.168.0.100",
        "quabo_socket": 4
    }
}
```