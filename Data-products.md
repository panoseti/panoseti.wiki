## image data:

    pkt_nsec: integer, nsec since last WR second (from quabo)
    pkt_sec: integer, 10 bits (from quabo)
    pkt_num: integer
    local_unix_time_sec: integer
    local_unix_time_usec: integer

    1024 pixels, unsigned 16 bit
     (If quabo_num is specified, 256 pixel, unsigned 8 bit data)
    possibly sum of several raw frames

## pulse height data
    time (same as image mode)
    quabo_num: integer 0..3
    pkt_num: integer
    256 pixels, 16 bit signed

## long pulse

TO BE DETERMINED

would be nice to write recent history of 20us frames

triggered by real search of 20 us high cadence data in octave steps, 90 degree phases..
           
       we need to store meta data that described the trigger:  
      (what octave and phase, what time, SNRa, SNRb, thresholdA, thresholdB, meanA, meanB) 
             
    and store all relevant 20 us image data ?  (see item 1 above) 

    unrelated note - 
     when there's an airplane or some strong interference, 
     we will likely get a lot of triggers from the same event, 
     at different octaves and phases. 
      might be useful to cull this so we don't write all triggers to file. 


## high cadence meta data (record every second) 
             voltages, currents, temperatures,  GPS time, WR time, NTP time
                see long list of meta data in my software description doc attached. 
                thresholds used (important if dynamic thresholds)
                
## low cadence meta data  (once per night ?) 
           where each module is pointing (center az, el, parallactic angle, module number, dome number)
           names and versions of software and gateware used for data taking
           GPS receiver data
           White rabbit switch and transceiver data
           flasher test results
           dome to dome timing test result
           which modules and quabos are working and producing data, which are not
           quabo configuration and setting data, other configuration and settings
           parameter/settings file used to set up stuff ? 
 
## all sky fish eye lens CCD camera  -   (to see clouds, airplanes, satellites). 
           archive sky image about once per second, with time/date stamp...
    the observatory usually has a camera like this - we could install one of our own, or use theirs...
