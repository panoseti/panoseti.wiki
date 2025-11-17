# Precise timing for the triggered events
## Overview
In each packet, we have two timestamps: White Rabbit(WR)/GNSS time and UNIX time.  
* WR/GNSS timestamp (`pkt_nsec`, which is the same as `NANOSEC` in the raw data packets from Quabo):  
  * This comes from either a GPS or White Rabbit time/frequency distribution system, and this is the time when the event is triggered.  
  * The accuracy is ~ns.  
* UNIX timestamp(`tv_sec` and `tv_usec`):  
  * It is from the DAQ nodes, and it's the time when the packet is received on the DAQ node.  
  * The accuracy is ~us or ~ms, which depends on the network delay, and the accuracy of the NTP sync on the DAQ node.  

## Get the precise timing
To get the precise timing, we need to **make sure the DAQ is synced to a NTP server first**:  
(The NTP server is the head node at Palomar Observatory.)
```
# run `chronyc sources` to check the NTP sync status

$ chronyc sources
MS Name/IP address         Stratum Poll Reach LastRx Last sample               
===============================================================================
^? 10.200.146.1                  3  10     0   51h   -579us[ -715us] +/-   23ms
```
The reason is `pkt_nsec` is just the precise nano second value, but we don't have the precise second value from Quabos.  
So, we need to combine the `tv_sec` with `pkt_nsec` for the precise timing.  
  
There are three situations:
1. The difference between `tv_usec` * 10^3 and `pkt_nsec` is in a reasonable range.  
   Let's say the difference is in 25*10^6 (25ms).  
   If so, the precise time should be 
   ```
   tv_sec  + pkt_nsec/10^9
   ```
2. `tv_usec` * 10^3 is much larger than `pkt_nsec`.  
   This means the NTP time is slower than GPS time, and the `tv_sec` is 1 second slower.  
   So, the precise time should be 
   ```
   tv_sec + 1 + pkt_nsec/10^9
   ```
3. `pkt_nsec` is much larger than `tv_usec` * 10^3.  
   This means the GPS time is slower than the NTP time, and the `tv_sec` is 1 second faster.  
   So, the precise time should be
   ```
   tv_sec - 1 + pkt_nsec/10^9
   ```
   The reference code is [here](https://github.com/panoseti/panoseti/blob/master/control/utils/pff.py#L238).  
   **Note:** The tiny difference is the 10-bit TAI time is used for the comparison, but it's not necessary.  
             We should be able to know the same information by comparing `tv_usec` and `pkt_nsec` in the data packet.