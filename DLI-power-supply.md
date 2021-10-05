The Quabos are powered via a Digital Loggers Inc. LPC9 power supply.
This can be remotely controlled in a number of ways.
Some docs:

* [REST-style API](https://public.digital-loggers.com/docs/branches/9d3fc59f1e529966fb18f218080302790744c63e/rest_style_api/html/index.html)
* [User's guide](https://public.digital-loggers.com/docs/branches/9d3fc59f1e529966fb18f218080302790744c63e/guide/html/apis.html)
* [SSH](https://www.digital-loggers.com/uom.html) I'm not sure this is relevant to us.

We used the REST API to make [a Python module for turning power to the Quabos on and off](
https://github.com/panoseti/panoseti/blob/master/control/power.py)