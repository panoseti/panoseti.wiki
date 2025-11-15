# Precise timing for the triggered events
In each packet, we have two timestamps: White Rabbit(WR)/GNSS time and UNIX time.  
* WR/GNSS timestamp:  
  * It is from Quabo(FPGA), and this is the time when the event is triggered.  
  * The accuracy is ~ns.  
* UNIX timestamp:  
  * It is from the DAQ nodes, and it's the time when the packet is received on the DAQ node.  
  * The accuracy is ~us or ~ms, which depends on the network delay, and the accuracy of the NTP sync on the DAQ node.  
