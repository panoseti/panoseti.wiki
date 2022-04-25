WR PTP Core uses a flash memory chip on the carrier as a default place for storing calibration parameters and an init script. The storage format of this information is organized in SDBFS filesystem.  
We have two options to initialize the filesystem in PANOSETI project. I prefer the first option. If you don't have a ethernet cable, the second option should also work.  
* **Option 1**: initialize the filesystem by using [panoseti_tftp](https://github.com/panoseti/panoseti/blob/master/control/panoseti_tftp.py) package.  
    1) prepare for the filesystem file  
    You can get the file [here](https://github.com/panoseti/panoseti/blob/master/control/wrpc_filesys), and then you need to put the file in the same directory as panoseti_tftp.py in.
    1) run the following code to upload the wrpc_filesys to the quabo  
    In the example, the IP address of the quabo is 192.168.3.248.
    ```python
        In [1]: from panoseti_tftp import tftpw

        In [2]: client = tftpw('192.168.3.248')

        In [3]: client.put_wrpc_filesys('wrpc_filesys')
        Upload wrpc_filesys to panoseti wrpc_filesys space successfully!
    ```  
    After you see "Upload wrpc...", the WR filesystem is initialized successfully.  

* **Option 2**: initialize the filesystem through wprc shell  
  This is the traditional method to initialize the filesystem.  
  1. connect a UART to USB convertor to the quabo  
![WR uart ports on quabo](https://github.com/panoseti/panoseti/blob/master/doc/wr_uart_ports.png)  
  2. connect to WR from host computer  
    You can use minicom or putty or any other software you want. The baudrate is 115200.  
    ```shell
        sudo minicom -D /dev/ttyUSB0 -b 115200
    ```
    After that, you should be able to see the wrpc shell.  
    ```shell
        wrc#
    ```
  3. run the following command to initialize the WR filesystem
    ```shell
        wrc# sdb fs 0
    ```
    After running the command, you will see
    ```shell
        filename: .             ; first: 2e0000; last: 32007f
        filename: wr-init       ; first: 2f0000; last: 2f00ff
        filename: calibration   ; first: 300000; last: 30007f
        filename: mac-address   ; first: 310000; last: 310005
        filename: sfp-database  ; first: 320000; last: 32007f
        Formatting SDBFS in Flash(0x2e0000)...
    ```
  4. write the sfp calibration data into the wr filesystem
    ```shell
        wrc# sfp add PS-FB-RX1310 238246 200870 -68098392
        wrc# sfp add PS-FB-TX1310 239642 199581 67434303
    ```
  5. use sfp show to make sure all the calibration data have been written into the filesystem
    ```shell
        wrc# sfp show              
        1: PN:PS-FB-RX1310     dTx:   238246 dRx:   200870 alpha: -68098392
        2: PN:PS-FB-TX1310     dTx:   239642 dRx:   199581 alpha: 67434303
    ```