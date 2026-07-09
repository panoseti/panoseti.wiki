## Metadata

Metadata includes:

* "Housekeeping data" send by quabos.  This includes various voltage levels and temperatures.
* Messages from the GPS receiver, including lat/long/altitude (I'm not sure why we store these; they don't change).
* Web power supply status
* White Rabbit switch status

The details of each type are shown below.

During a session, each of these is captured by a daemon
and stored in a Redis database
(this database stores the current value of each source, not a history).

A script periodically reads data from Redis and transfers it to
a time-series database, InfluxDB, from which it can be viewed using Grafana.

When a recording run is in progress, a script reads data from Redis
and writes it to a PFF file which is part of the run's output.

![Meta data flow](https://github.com/panoseti/panoseti/blob/master/doc/metadata.png?raw=true)

## Redis structure

Housekeeping data is started as a hashset (HSET),
allowing multiple key value assignments to a specific key.
For example, quabo housekeeping data is stored in the HSET QUABO_quabo ID,
with the key value pairs for packet number, voltages, current, and acquisition mode.

## Other possible metadata
```
low cadence meta data  (once per night ?) 
    where each module is pointing (center az, el, parallactic angle, module number, dome number)
    names and versions of software and gateware used for data taking
    flasher test results
    dome to dome timing test result
 
all sky fish eye lens CCD camera  -   (to see clouds, airplanes, satellites). 
    archive sky image about once per second, with time/date stamp...
    the observatory usually has a camera like this - we could install one of our own, or use theirs...
```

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

# Grafana
<img width="100%" height="auto" alt="Grafana-metadata-dashboards" src="https://github.com/user-attachments/assets/cc899c9d-9a0f-4de5-a5e6-a5e58017d1cf" />
