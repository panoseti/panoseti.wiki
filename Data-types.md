## 8 bit image data

The main science sky survey mode.
Only OK for short integration times < = 20 us to avoid overflow.
1024 pixels per frame.

Main header:

Per-frame header: time stamp (start of integration).
                
## 16 bit image data

Useful for longer integration times
1024 pixels per frame.

Main header:

Per-frame header: time stamp (start of integration).
              
## 16 bit sum of several image frames

eg: when we add 64  20us frames together to get a 1.28 ms frame, which we plan to archive.
(16 bits should be enough here,  allows for summing up to 256 8 bit frames).
1024 pixels per frame.
  
Main header:

Per-frame header: time stamp (start of integration).
                 
4)    triggered image data: 
         triggered by real search of 20 us high cadence data (perhaps in octave steps, 90 degree phases....) 
       we need to store meta data that described the trigger:  
      (what octave and phase, what time, SNR, threshold used, local RMS, local mean)
             
    and store elevant 20 us image data ?  (see item 1 above) 

   note - 
     when there's an airplane or some strong interference, 
     we will likely get a lot of triggers from the same event, 
     at different octaves and phases. 
      might be useful to cull this so we don't write all triggers to file. 


5)  pulse height data  (pulse height data is 16 bit) 
         1024 pixels from module
                   time stamp (to ns precision)
         
6) very high cadence targetted imaging data

              (when we want to record images at very high cadence (10 or 20 us), and we know where the source is on the sky,  
                we only have to write ~256 pixels from two modules, one module in each dome)
  
               256 pixels from module, (1 byte per pixel) 
                   time stamp  
    
7)  triggered coincident pulse height event:  

        pulse height data from both of the relevant quabos:   
                  256 pixels from module - 16 bits/pixel

         20 us image data from both of those quabo's, before and after the event:                      
                        ~~16  frames of 20us 256 pixel 8bit/pixel images before the event, 
                        ~~16  frames of 20us 256 pixel 8bit/pixel images after the event                  

8)  high cadence meta data (record every second) 
             voltages, currents, temperatures,  GPS time, WR time, NTP time
                see long list of meta data in software description doc attached. 
                thresholds used (important if dynamic thresholds)
                pixels that are blanked ?

9) low cadence meta data  (once per night ?) 
           where each module is pointing (center az, el, parallactic angle, module number, dome number)
           names and versions of software and gateware used for data taking
           GPS receiver data
           White rabbit switch and transceiver data
           flasher test results
           dome to dome timing test result
           which modules and quabos are working and producing data, which are not
           quabo configuration and setting data, other configuration and settings
           parameter/settings file used to set up stuff ? 

 10)  probably not stored in a FITS file ?? 
          all sky fish eye lens CCD camera  -   (to see clouds, airplanes, satellites). 
           archive sky image about once per second, with time/date stamp...
    the observatory usually has a camera like this - we could install one of our own, or use theirs...