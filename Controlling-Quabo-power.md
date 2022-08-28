The Quabos are powered via Digital Loggers Inc. LPC9 Web power switches (WPS).
The power can be turned on or off with

    power.py [wps1] [on|off]

If run with no argument, it shows the current status.

A WPS name (from obs_config.json) can be specified.
The default is "wps".

IMPORTANT: when you get a new WPS, you must configure it
(using its web interface) to allow HTTP RPCs.
In "Access Settings", check the boxes for
```
Allow legacy plaintext login methods
Allow legacy state-changing GET requests
```
## Docs

Some docs on the power switch:

* [REST-style API](https://public.digital-loggers.com/docs/branches/9d3fc59f1e529966fb18f218080302790744c63e/rest_style_api/html/index.html)
* [Another REST-style API](https://www.digital-loggers.com/curl.html).  We're using this one.
* [User's guide](https://public.digital-loggers.com/docs/branches/9d3fc59f1e529966fb18f218080302790744c63e/guide/html/apis.html)
* [SSH](https://www.digital-loggers.com/uom.html)