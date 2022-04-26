## SFP transceiver requirements
The SFP transceiver requirements for White Rabbit are as follow:  
* In PANOSETI project, the SFP transceivers for WR should be ordered from FiberStore([SFP-GE-BX10U-1310](https://www.fs.com/products/35733.html?attribute=1816&id=309090) and [SFP-GE-BX10D-1490](https://www.fs.com/products/35734.html?attribute=1816&id=309091)), and they should be re-programmed, and labeled as PS-FS-TX1310 or PS-FS-RX1310.  
* The 1Gbit bidirectional transceivers for WR using [single mode fiber](https://www.fs.com/search_result?keyword=single%20mode%20fiber%20lc%20to%20lc).  
* The type of the single fiber should be a [G652](https://ohwr.org/project/white-rabbit/wikis/SFP#fibre-g652-type), which is optimised for 1310nm.
* Two different kinds of SFP transceivers should be used on the quabo side and WRS side. To get the best performance, we need to use PS-FB-RX1310 on the WRS side, and use PS-FB-TX1310 on the quabo side.  
More information about the SFP transceiver requriements for WR can be found here([1](https://ohwr.org/project/white-rabbit/wikis/SFP),[2](https://ohwr.org/project/white-rabbit/wikis/non-compliantSFP)).  
![sfp_transceiver_requirements](https://github.com/panoseti/panoseti/blob/master/doc/sfp_transceiver_requirements.jpg)   
## Re-Program SFP transceivers
We use fiber store SFP transceivers in PANOSETI project, and we finish the calibration work for the transceivers. The two transceivers have the same part number in the EEPROM, so we need to re-program them, so that WR can recognize both of them. You need some hardware and software to finish the re-program work.  
1. prepare a Raspberry Pi  
We use a Raspberry Pi for sfp transceivers reprogramming, so that’s the key
hardware you need. At the same time, We also need a sfp connector, which is
another hardware you need. Here is a picture of the hardware. At last, don’t forget to prepare for a monitor(with HDMI lane), a keyboard and a mouser, because Raspberry Pi is like a tiny computer, on which you can run some python code.  
![rpi_and_connector](https://github.com/panoseti/panoseti/blob/master/doc/rpi_and_connector.png)  
The connection between the raspberry pi and sfp connector is as follow.  
![rpi_connection](https://github.com/panoseti/panoseti/blob/master/doc/rpi_connection.png)  
2. enable IIC interface on your Raspberry Pi
    ```shell
        sudo raspi-config
    ```
   Then select "Interface Options-->I5 I2C-->Yes!"
3. install wiringpi
    ```shell
        sudo pip install wiringpi
    ```
4. clone and run the python code for re-programming  
    You can clone the repository to your raspberry pi
    ```
        git clone https://github.com/panoseti/sfp_reprogram.git
    ```   
    and then run FiberStore_SFP_Reprogram.py as root.   
    ```shell
        sudo python FiberStore_SFP_Reprogram.py
    ```
    If everything goes well, you should see  
![program_sfp_transceivers](https://github.com/panoseti/panoseti/blob/master/doc/program_sfp_transceivers.png)  
    The printed out information is as follow:  
    (1) The original part number of the sfp transceiver;  
    (2) The part number you want to write to your sfp transceiver: there are two default part numbers: PS-FB-TX1310 and PS-FB-RX1310.   
    You can also use whatever you want as the part number.  
    ***Note:*** The max length of the part number is 16 bytes.    
    (3) Make your choice. (We write “PS-FB-RX1310” to the sfp transceiver, so we
    select ‘1’)  
    (4) Raspberry Pi is writing part number to sfp transceiver, and calculate the checksum, and write it to sfp transceiver at the same time.  
    (5) Raspberry Pi reads back the part number from sfp transceiver, so that you can confirm it.  
    The time of writing part number is about 5s.

## Part number of the SFP transceivers
The part number of SFP transeivers for WR in PANOSETI is like this:  
```
    PS-FB-TX1310
```  
Which means **P**ano**S**eti-**F**i**B**erStore-**TX** wavelength is **1310**nm.

## Checksum
During the test, I found that WR-LEN doesn’t care about the checksum, but WRPC
working on quabo checks the checksum, so it’s better to write the correct checksum
to sfp transceviers, when you reprogram it.
The checksum the 64th byte in the sfp transceiver flash, and here is the code
about how to calculate it.
```python
    def SFP_Checksum(dev_addr):
        sum = 0
        data = 0
        ds = wpi.wiringPiI2CSetup(dev_addr)
        for addr in range(0,63):
            data = wpi.wiringPiI2CReadReg8(ds,addr)
            sum = sum + data
        checksum = sum&0xff
        print('checksum=0x%x'%(checksum))
        return (checksum)
```
It just sums the first 63 bytes, and the lowest byte is the checksum value.
It’s easy, but important, or WR on quabo can’t detect your reprogrammed sfp
transceivers.