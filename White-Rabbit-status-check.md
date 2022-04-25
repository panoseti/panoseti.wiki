To make sure WRPC work well, we need to check the status of WRPC, which are from WRS through SNMP.  
For now, we can check three status by using [panoseti_snmp](https://github.com/panoseti/panoseti/blob/master/control/panoseti_snmp.py) package.
## WR status
* Part numbers of SFP transceivers  
  We do the calibration for the FiberStore SFP transceivers, and re-program them, so we need to make sure the SFP transceivers used in PANOSETI system is the re-programmed ones.  
  wrs_snmp.sfppn() can get the part number of 18 sfp transceivers used in the WRS.
```python
    In [1]: from panoseti_snmp import wrs_snmp

    In [2]: wrs=wrs_snmp('10.0.1.36')

    In [3]: wrs.sfppn()
    Out[3]: 
    ['',
    'SFP-T',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    'PS-FB-RX1310',
    'PS-FB-RX1310',
    'AXGE-3454-0531',
    'SFP-T',
    '',
    '']
```
The part number should be **'PS-FB-RX1310'** or **'PS_FB_TX1310'**.
* link status  
  We also need to check the link status, so that we can know the whether the fiber connection is good or not.  
  wrs_snmp.linkstatus() can get the link status from WRS.  
```python
    In [1]: from panoseti_snmp import wrs_snmp

    In [2]: wrs=wrs_snmp('10.0.1.36')

    In [3]: wrs.linkstatus()
    Out[3]: 
    ['1',
    '2',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1',
    '1']
```
If the returned value is '1', the link status is down;  
If the returned value is '2' the link status is up.  
* softpll status  
  Softpll status is related to the 10MHz and 1PPS connected to the WRS, when it's working on GrandMaster mode.  
  wrs_snmp.pllstatus() can get the softpll status from WRS.
```python
    In [1]: from panoseti_snmp import wrs_snmp

    In [2]: wrs=wrs_snmp('10.0.1.36')

    In [3]: wrs.pllstatus()
    Out[3]: ['3']
```
If the returned value is '1', the softpll is locked;  
If the returned value is '2', the softpll is unlocked, so you need to check the 10MHz and 1PPS, and then reboot the WRS;  
If the returned value is '3', it means the WRS lost the 10MHz, but now the 10MHz is back, so it's also better to check the 10MHz and 1PPS.  
[panoseti_snmp_demo.py](https://github.com/panoseti/panoseti/blob/master/control/panoseti_snmp_demo.py) gives an example about how to use the wrs_snmp to check the three WR status. You can run the following command to check the status.
```shell
    wei@panoseti:~/panoseti/control$ ./panoseti_snmp_demo.py 
    *****************WR-SWITCH SFP CHECK***********************
    WR-SWITCH(10.0.1.36) : sfp 2 is SFP-T           [ FAIL ]
    WR-SWITCH(10.0.1.36) : sfp13 is PS-FB-RX1310    [ PASS ]
    WR-SWITCH(10.0.1.36) : sfp14 is PS-FB-RX1310    [ PASS ]
    WR-SWITCH(10.0.1.36) : sfp15 is AXGE-3454-0531  [ FAIL ]
    WR-SWITCH(10.0.1.36) : sfp16 is SFP-T           [ FAIL ]
    
    Error : Please check the sfp transceivers!!
    
    *****************WR-SWITCH LINK CHECK***********************
    WR-SWITCH(10.0.1.36) : Port 1 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port 2 LINK_UP  
    WR-SWITCH(10.0.1.36) : Port 3 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port 4 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port 5 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port 6 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port 7 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port 8 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port 9 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port10 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port11 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port12 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port13 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port14 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port15 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port16 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port17 LINK_DOWN
    WR-SWITCH(10.0.1.36) : Port18 LINK_DOWN
    ***************WR-SWITCH SoftPLL CHECK**********************
    WR-SWITCH(10.0.1.36) SoftPLL Status: WEIRD STATUS(3)
    Please Check 10MHz and 1PPS!!!
```
## Check other status
Now, we just check three status in WRS. We can check other status if we want in the future.  
To check other status, what we need to do is modify the wrsSnmpObjs in [panoseti_snmp](https://github.com/panoseti/panoseti/blob/master/control/panoseti_snmp.py). wrsSnmpObjs is a dictionary, in which the key is the method in wrs_snmp class, and the value is the objects we want to check.  
For example, the original dictionary is as follow:
```python
    wrsSnmpObjs={'sfppn'         : 'WR-SWITCH-MIB::wrsPortStatusSfpPN' , \
                 'linkstatus'    : 'WR-SWITCH-MIB::wrsPortStatusLink'  , \
                 'pllstatus'     : 'WR-SWITCH-MIB::wrsSoftPLLStatus'         }
```
If we want to check wrsSpllDelCnt, what we need to is
```python
    wrsSnmpObjs={'sfppn'         : 'WR-SWITCH-MIB::wrsPortStatusSfpPN' , \
                 'linkstatus'    : 'WR-SWITCH-MIB::wrsPortStatusLink'  , \
                 'pllstatus'     : 'WR-SWITCH-MIB::wrsSoftPLLStatus'   , \
                 'splldelcnt'    : 'WR-SWITCH-MIB::wrsSpllDelCnt'            }

```
Then you should be able to check the wrsSpllDelCnt by calling wrs_snmp.splldelcnt().