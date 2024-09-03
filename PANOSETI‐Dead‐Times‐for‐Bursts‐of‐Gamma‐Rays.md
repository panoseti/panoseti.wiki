# FIFO used in the PANOSETI firmware
A figure about the fifos used in the design is here:
![FIFO-Info](https://github.com/panoseti/panoseti/blob/master/doc/fifo-info.png)

We have three main fifos in the design, which are implemented in the maroc_dc core: fifo_64_to_32(fifo-0) and fifo_32_by_512(fifo-1), and PH_FIFO(fifo-2).

* how long does it take the quabo to readout the 256 pulse heights and put them into a fifo? 

   The LTC2170 is a 12bit, 25MSps ADC, and 4 pulse heights are written into the fifo-0  in parallel.  
   So it takes 10ns (100MHz) * 256 = 2.56us to write the 256 pulse heights into the fifo-0.

* how deep is that fifo?

   For fifo-0, it's 64bits * 512, so it can store 8 ph packets;  
   For fifo-1, it's 32bits * 256, so it can store 2 ph packets;  
   For fifo-2, ti's 16bits * 256, so it can store 1 ph packet.  

   In our application, I think the first fifo is what we most care about, as it's connected to the ADC directly.  
   All of the fifo clock is 100MHz, so if the system is busy, the data will be held in the first fifo.  

* are there other fifos, perhaps in the Gbit ethernet readout system ?

   There should have FIFO in the AXI 1G/2.5G Ethernet subsystem IP, which is used in our project.  
   Wei took a look at the datasheet of the IP, but didn't find the information about it.  

# Summary
## From Dan:  

when a pulse height event occurs (in the cherenkov  case, an "event" is triggered if there are 2 pixels above threshold), 
the quabo takes 2.5 us to read the pulse height data into a FIFO. and then the quabo will be ready for the next pulse height event. 
(2.5 us dead time).

but if more than ~16 triggers occur in < 40us, where each trigger spaced by more than 2.5 us,
(any triggers during the 2.5 us dead time will be ignored),  then some of the subsequent triggers will not be recorded.    
this is because panoseti's average data rate is limited by 1 Gbit ethernet.   
if we are reading out all 1024 pixels, at 16 bits/pixel, this average rate is about 60,000 pulse height events per second.    

so we can record up to 16 cherenkov events in a burst if the burst is less than about 40 us, 
but for bursts longer than that, after the first 40 us, we will start to lose some of the burst events if the average rate exceeds 60K/sec.    

if we need to go faster than 60K/sec average rate, we could record fewer pixels, or compress the pulse height data before we transmit it, 
(it's pretty compressible, even with lossless compression)),  or  perhaps use 10Gbit ethernet instead of 1G.    

for detecting very high rate short bursts of gamma rays (e.g. a 10 gamma ray burst, all 10 gamma rays in < 100 ns ), 
we could also consider increasing the programmable shaping time, which is currently ~10 ns.   
but increasing the shaping time adds pulse-pile-up noise from the sky background.    

## From Jamie:  

For any standard gamma-ray source this deadtime will not be an issue. The flux of gamma-rays is very low, especially at PANOSETI energies. 

We also definitely want to keep the pulse shape as short as possible - it's not worth the sacrifice of increased night sky background in every shower image, just to have the chance of catching something which very likely doesn't exist (or has an intensity far below the PANOSETI detection threshold).  