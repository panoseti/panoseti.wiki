## 8 bit raw image data: 

             1024 pixels from dome A module
             1024 pixels from corresponding dome B module 
                  time stamp  (start of integration)
                  module number
                  integration time
                  threshold used for photon counting in A

## 16 bit raw image data:

             1024 pixels from dome A module
             1024 pixels from corresponding dome B module 
              time stamp
              module number
              threshold used for photon counting in A
              threshold used for photon counting in B

## 16 bit sum of several image frames:

         eg: when we add 64  20us frames together to get a 1.28 ms frame

             1024 pixels from dome A module
             1024 pixels from corresponding dome B module 
                  time stamp  (start of integration)
                   module number
                   threshold used for photon counting in A
                   threshold used for photon counting in B
                   number of images added together

## triggered image data: 

         triggered by real search of 20 us high cadence data in octave steps, 90 degree phases..
           
       we need to store meta data that described the trigger:  
      (what octave and phase, what time, SNRa, SNRb, thresholdA, thresholdB, meanA, meanB) 
             
    and store all relevant 20 us image data ?  (see item 1 above) 

    unrelated note - 
     when there's an airplane or some strong interference, 
     we will likely get a lot of triggers from the same event, 
     at different octaves and phases. 
      might be useful to cull this so we don't write all triggers to file. 


## pulse height data  (all pulse height data is 16 bit) 
         1024 pixels from dome A module
         1024 pixels from corresponding dome B module 
                   time stamp  
                   module number
                   threshold used for pulse height trigger in A
                   threshold used for pulse height trigger in B
         

## very high cadence targetted imaging data

              (when we want to record images at very high cadence (10 or 20 us), and we know where the source is on the sky,  
                we only have to write 256 pixels from two modules, one module in each dome)
  
               256 pixels from dome A module, (1 byte per pixel) 
               256 pixels from corresponding dome B module  (1 byte per pixel)
                   time stamp  
                   module number
                   quabo number  
                   threshold used for photon counting in A
                   threshold used for photon counting in B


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




           

 


Attachments area
Displaying TALKING PIANO - Can You Understand What the Piano Says and Sing?.