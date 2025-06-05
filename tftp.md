# FTP-based quabo operations

This document is about how to use the python script 'panoseti_tftp.py'. If you just
want to use it, read part2, ”How to use panoseti_tftp”; if you are a designer, or you
want to know more about it, read part3, “Memory Map”.

## Python package requirement
This python package is based on another open source python package, tftpy,
so we need to install tftpy first.

    pip3 install tftpy

I tested it on python3.x, so it’s better to use python3.x.

## How to use panoseti_tftp
You should import panoseti_tftp to your python script first, and then make a
connection to tftp server. The ip address here is the ip of tftp server.

    from pantoseti_tftp import tftpw
    client = tftpw('192.168.1.11')

Then the following methods can be used.

### get_flashuid(filename=’flashuid’)

You can get an 8-BYTE flash device UID here, which is unique.
The default filename is flashuid, and you can change it to what you want.

### get_wrpc_filesys(filename=’wprc_filesys’)

This is used to get “wrpc file system” from flash chip, which contains sfp
calibration data for WR, mac address of WR and so on.
Maybe we need to have a backup of the “wrpc file system”, so you can
download it by using this method.
The default filename is “wrpc_filesys”, and you can change it to what you want.

### get_mb_file(filename=’mb_file’)

This is used to get microbalze file, which contains the information about focus
motor position and so on.
The default filename is ‘mb_file’, and you can change it to what you want.

### put_wrpc_filesys(filename)

You can put a “wrpc file system” to the flash chip by using this method, and
make sure the “file system” is got from quabo by using get_wrpc_filesys().
If the file you want to put to wrpc_filesys space is not got by using
get_wrpc_filesys(), you will not do it successfully.

### put_mb_file(filename)

You can put a microbalze file to the flash chip by using this method, but make
sure the size of the file is not more than 1MB, or it will not write to the flash
successfully.
If you try to write a file larger than 1MB:

### put_bin_file(filename)
You can put a bin file to the flash chip by using this method, which is the “silver”
firmware on the flash chip.

### reboot()
This method is to make the fpga reboot from the “silver” firmware.
Because the fpga is reboot, tftp will get no response from the fpga, it will try to
send cmds several times, but that’s ok, just ignore it. If it works well, you can get
housekeeping data successfully 30s later.
If you can’t get the housekeeping data, just re-power the system, and call put
the bin file again, and then call reboot() again.

## Memory Map

In our design, the memory map is as follow:

    Address                  Size(MB) Content
    0x00000000----0x006FFFFF 7        Golden Firmware
    0x00700000----0x00DFFFFF 7        Empty
    0x00E00000----0x00F0FFFF 1.1      WRPC File System
    0x00F10000----0x0100FFFF 1        MicroBlaze File
    0x01010000----end        x        Silver Firmware

So each method has it’s default address, which means the related files starts from
this “addr”.
(You should shift 8 bits to right on the bin file addr, and then set it as
reboot addr)
If the memory map changes in the future, don’t forget to change the default
addr value in the panoseti_tftp package.