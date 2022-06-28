NEEDS TO BE CLEANUP UP AND COMPLETED

WHAT EXACTLY IS THIS DOCUMENTING?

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


# Metadata

## Quabo Housekeeping data

Please see page 7-8 of Quabo Packet Interface Document [here](https://github.com/panoseti/panoseti/blob/master/doc/Panoseti_Quadrant_Board_Interface.pdf)
for descriptions of each field of the housekeeping data.
```
{
    QUABO_1016: {
        SYSTIME: 2021-09-08T11:01:32Z
        BOARDLOC: 1016
        HVMON0: 55.42338
        HVMON1: 55.20866
        HVMON2: 55.41118
        HVMON3: 55.14034
        HVIMON0: 331.3176
        HVIMON1: 317.0682
        HVIMON2: 342.0237
        HVIMON3: 289.4838
        RAWHVMON: 72.70224
        V12MON: 1.19004428
        V18MON: 0.89135087
        V33MON: 1.6349472
        V37MON: 1.8620994000000002
        I10MON: 987168.0
        I18MON: 367038.0
        I33MON: 112757.4
        TEMP1: 14.125
        TEMP2: 79.7875576745617
        VCCINT: 0.9844207763671875
        VCCAUX: 1.7895355224609375
        UID: 0x0006000600060006
        SHUTTER_STATUS: 0
        LIGHT_SENSOR_STATUS: 0
        FWID0: 600566523
        FWID1: 808530230
        StartUp: 0
}
```
## GPS Primary Data
Example
```
{
    GPSPRIM: {
        GPSTIME: 2021-10-15T22:2:35Z
        TOW: 511355
        WEEKNUMBER: 2179
        UTCOFFSET: 18
        TIMEFLAG: GPS
        PPSFLAG: GPS
        TIMESET: 1
        UTCINFO: 1
        TIMEFROMGPS: 1
        TV_UTC: 2021-10-15 22:02:17.098821+00:00
}
```
## GPS Secondary Data
Example
```
{
    GPSSUPP: {
        RECEIVERMODE: Over-Determined Clock
        DISCIPLININGMODE: Normal (Locked to GPS)
        SELFSURVEYPROGRESS: 0
        HOLDOVERDURATION: 13
        DACatRail: 0
        DACnearRail: 0
        AntennaOpen: 0
        AntennaShorted: 0
        NotTrackingSatellites: 0
        NotDiscipliningOscillator: 0
        SurveyInProgress: 0
        NoStoredPosition: 0
        LeapSecondPending: 0
        InTestMode: 0
        PositionIsQuestionable: 0
        EEPROMCorrupt: 1
        AlmanacNotComplete: 0
        PPSNotGenerated: 0
        GPSDECODINGSTATUS: Doing fixes
        DISCIPLININGACTIVITY: Phase locking
        SPARESTATUS1: 0
        SPARESTATUS2: 0
        PPSOFFSET: -0.12924177944660187
        CLOCKOFFSET: 0.028593793511390686
        DACVALUE: 560011
        DACVOLTAGE: 2.6703405380249023
        TEMPERATURE: 43.86880111694336
        LATITUDE: 0.6517513964660384
        LONGITUDE: -2.1229861132089614
        ALTITUDE: 1250.6873726891354
        PPSQUANTIZATIONERROR: -13.563042640686035
}
```
## White Rabbit Switch Data

In future we would like to add some sort of way to allow for specifying the difference between different white rabbit switches, such as grand master, master, or slave.

Example
```
{
    WRSWITCH: {
        Port 1_LINK: 0
        Port 2_LINK: 1
        Port 3_LINK: 1
        Port 4_LINK: 0
        Port 5_LINK: 0
        Port 6_LINK: 0
        Port 7_LINK: 0
        Port 8_LINK: 0
        Port 9_LINK: 0
        Port10_LINK: 0
        Port11_LINK: 0
        Port12_LINK: 0
        Port13_LINK: 0
        Port14_LINK: 0
        Port15_LINK: 0
        Port16_LINK: 0
        Port17_LINK: 0
        Port18_LINK: 0
}
```