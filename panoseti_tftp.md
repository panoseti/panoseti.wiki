Panoseti_tftp

User Manual V1.0.1

Wei

12-12-2019

This document is about how to use the python script--panoseti_tftp. If you just
want to use it, read part2--”How to use panoseti_tftp”; if you are a designer, or you
want to know more about it, read part3--“Memory Map”.

1. Python package requirement
This python package is based on another open source python package--tftpy,
so we need to install tftpy first.
I tested it on python3.x, so it’s better to use python3.x.

2. How to use panoseti_tftp
You should import panoseti_tftp to your python script first, and then make a
connection to tftp server. The ip address here is the ip of tftp server.
Then there are 8 methods can be used.

2.1 help()
By using help(), you can get some help information about the methods.

2.2 get_flashuid(filename=’flashuid’)
You can get an 8-BYTE flash device UID here, which is unique.
The default finename is flashuid, and you can change it to what you want.

2.3 get_wrpc_filesys(filename=’wprc_filesys’)
This is used to get “wrpc file system” from flash chip, which contains sfp
calibration data for WR, mac address of WR and so on.
Maybe we need to have a backup of the “wrpc file system”, so you can
download it by using this method.
The default filename is “wrpc_filesys”, and you can change it to what you want.

2.4 get_mb_file(filename=’mb_file’)
This is used to get microbalze file, which contains the information about focus
motor position and so on.
The default filename is ‘mb_file’, and you can change it to what you want.

2.5 put_wrpc_filesys(filename)
You can put a “wrpc file system” to the flash chip by using this method, and
make sure the “file system” is got from quabo by using get_wrpc_filesys().