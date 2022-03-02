Instructions for installation of Hashpipe can be found at https://casper.astro.berkeley.edu/wiki/HASHPIPE

## Building the hashpipe program

Clone the github repository.  Navigate into the 'daq' directory and run the following

    sudo make
    sudo make install
    ./HSD_init

Everything  should  be  running  properly  at  this  point.   You  can  stop  HSD_PANOSETI  from  the terminal by using Ctl+C

If you can see a similar output below everything is working.

    initing  thread 'HSD_net_thread' with databufs 0 and 1
    hashpipe_databuf_create: shared memory key 80010002 already exists

    -----------Start Setup of Input Thread--------------
    -----------Finished Setup of Input Thread------------

    inited   thread 'HSD_net_thread'
    initing  thread 'HSD_compute_thread' with databufs 1 and 2
    hashpipe_databuf_create: shared memory key 80010002 already existshashpipe_databuf_create: shared memory key 80010003 already exists

    -----------Start Setup of Compute Thread--------------
    Created Module Pair: 3.248-251 and 0.4-7
    -----------Finished Setup of Compute Thread-----------

    inited   thread 'HSD_compute_thread'
    initing  thread 'HSD_output_thread' with databufs 2 and 3
    hashpipe_databuf_create: shared memory key 80010003 already exists

    -----------Start Setup of Output Thread--------------
    Save Location: /media/panosetigraph/4TB_SSD/
    Config Location: ./module.config
    ------------------SETTING UP REDIS ------------------
    Connected to Redis

    ---------------SETTING UP DATA File------------------
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=1,bpp=0,dome=0,module=254,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=2,bpp=0,dome=0,module=254,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=3,bpp=0,dome=0,module=254,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=4,bpp=0,dome=0,module=254,seqno=0.pff
    Created Data file for Module 254
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=1,bpp=0,dome=0,module=1,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=2,bpp=0,dome=0,module=1,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=3,bpp=0,dome=0,module=1,seqno=0.pff
    Created file /media/panosetigraph/4TB_SSD/obs=LICK,st=Mon_Sep_13_02:21:42_2021/st=Mon_Sep_13_02:21:42_2021,dp=4,bpp=0,dome=0,module=1,seqno=0.pff
    Created Data file for Module 1
    Use Ctrl+\ to create a new file and Ctrl+c to close program
    -----------Finished Setup of Output Thread-----------

    inited   thread 'HSD_output_thread'
    starting thread 'HSD_output_thread' with databufs 2 and 3
    ---------------Running Output Thread-----------------

    starting thread 'HSD_compute_thread' with databufs 1 and 2

    ---------------Running Compute Thread-----------------

    starting thread 'HSD_net_thread' with databufs 0 and 1

    ---------------Running Input Thread-----------------


## Debugging the Hashpipe program

The start script has an option telling it to start the quabos,
and have them generate data,
but not start recording data.
You can then log into a DAQ nodes
and manually start/stop the DAQ program.