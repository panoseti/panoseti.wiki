[qc.py](https://github.com/panoseti/panoseti/blob/master/control/qc.py) is a command-line interface
to [the Quabo device driver](wiki/Quabo-device-driver).
It can be used in two ways: interactive and non-interactive.

## Interactive mode

To use the script interactively, run it with no arguments, e.g.

    qc.py

You will be prompted for the IP address of the Quabo you want to control.
You will then be prompted to enter a command:

    "M" to load only the MAROC setup parameters from quabo_config.txt,
    "B" to calibrate PH Baseline,
    "V" to load only the HV values from quabo_config.txt,
    "v chan value" to adjust individual HV values (0..3, 0..65535),
    "VV" to turn off all HVs,
    "A" to load only the acquisition mode parameters from quabo_config.txt,
    "T" to load the trigger mask values from the quabo_config.txt file,
    "R" to send a system reset,
    "ST steps" to move the focus stepper (1..50000; 0 to recalibrate),
    "SHO" to open shutter with previous firmware(<= V11.1),
    "SHC" to close shutter with previous firmware(<= V11.1),
    "FAN speed" to set fan speed (0..15),
    "SHO_NEW" to open shutter with new firmware(> V11.1),
    "SHC_NEW" to close shutter with new firmware(> V11.1),
    "LF0" to select Led Flasher0 on mobo with new firmware(>= V11.8)
    "LF1" to select Led Flasher1 on mobo with new firmware(>= V11.8)
    "HK": read a housekeeping packet
    or "q" to quit

## Non-interactive mode

You can run the script as

    qc.py CMD1 CMD2 ...

where CMDx is any of the commands listed above.
This lets you control Quabos from C++ or PHP programs using system().
