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
                    "number": 0,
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
                    "number": 1,
                    "quabos": [
                        {
                            "ip_addr": "128.1.2.5",
                            "board_id": "0"
                        },
                        {
                            "ip_addr": "128.1.2.6",
                            "board_id": "1"
                        }
                    ]
                }
            ]
        },
        {
            "name": "south",
            "modules": [
            ]
        }

    ],
    "ups": {
        "url": "http://admin:1234@192.168.0.100",
        "quabo_socket": 4
    }
}
```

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

## Miscellaneous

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