[quabo_driver.py](https://github.com/panoseti/panoseti/blob/master/util/quabo_driver.py) is a Python device driver for controlling Quabo boards.
It defines a class QUABO that represents a Quabo board.  Example usage:

    import quabo_driver
    q = quabo_driver.QUABO("128.3.2.1")
    q.shutter(True)   # close the shutter
    ...
    q.close()

The constructor takes the IP address of the Quabo.
An optional 2nd argument is the path of the configuration file;
the default is "config/quabo_config.txt".

## Operations

The available operations:

    send_maroc_params()

Parse the Maroc parameters from the config file and send them to the quabo.

    send_trigger_mask()

Parse the trigger mask parameters from the config file and send them to the quabo.

    send_goe_mask()

Parse the goe mask parameters from the config file and send them to the quabo.

    calibrate_ph_baseline(path)

"path" is the name of an output file.
Get the pulse height baseline and write to this file.

    hv_config()

Parse the high voltage info from the config file for all channels and send to quabo.

    hv_chan(channel, value)

Set the high voltage for the given channel (0..3) to the given value (0..65535)

    hv_zero()

Set the high voltage for all channels to zero.

    send_acq_paramaters()

Parse data acquisition parameters from the quabo config file and send them to the quabo.

    send_trigger_mask()

Parse PH trigger params from the quabo config file and send them to the quabo.

    reset()

Reset the quabo.

    focus(steps)

Set the focus (1..50000, 0 to recalibrate)

    shutter(closed)

Depending on the argument, close or open the shutter.
Use with old firmware (<= V11.1).

    fan(speed)

Set the fan speed (0..15).

    shutter_new(closed)

Depending on the argument, close or open the shutter.
Use with new firmware (> V11.1).

    lf(value)

Select LED flasher 0 or 1.
Use with firmware (>= V11.8)

## Notes

* Some of the operations can throw an exception if something goes wrong
(e.g. the quabo fails to send an expected packet).
* None of the operations has a return code; you don't know if they succeeded.
We might want to fix this, e.g. by using the variant where the Quabo echoes the command message.
* Some of the operations get info (e.g. data acquisition mode) from a Quabo config file;
we might want variants where you supply info directly.
* A QUABO object stores state info about the Quabo: shutter state, MAROC registers, etc.
This is needed because, for example, there's no command to set the HV for a single channel:
you have to set all 4, which means that if you want to change one you need to know
the values of the others.
* A Python program can communicate with multiple Quabos by creating
a QUABO object for each one.