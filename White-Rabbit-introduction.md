## What's White Rabbit?
The White Rabbit Project is a multilaboratory, multicompany and multinational collaboration to develop new technology that provides a versatile solution for control and data acquisition systems.  

The main features of the White Rabbit Network are:
* sub-nanosecond accuracy and picoseconds precision of synchronization  
* connecting thousands of nodes  
* typical distances of 10 km between network elements  
* Gigabit rate of data transfer  
* fully open hardware, firmware and software 
* commercial availability from many vendors  

More detailed information about White Rabbit can be found [here](https://white-rabbit.web.cern.ch/), and some papers can be found here([1](https://cds.cern.ch/record/1743073), [2](https://ieeexplore.ieee.org/abstract/document/6070148?casa_token=yJQAZQQ_H68AAAAA:QHpAEn4EmofPcLJZpzafdEmm6Yp6WsrOJzT5V_dm2Kjum6KlqlE-4nBz-9cAsDuwOlyLw6Ua), [3](https://ieeexplore.ieee.org/abstract/document/7383303?casa_token=2_jGmD9CbkoAAAAA:53F8ZwRhXnoDTBQDB3katr5XrE2wauI9nHgqIFsmT2wmaOPqglp-mNJ3-raIDs6Yq3yRNjZB)).  

## White Rabbit products in PANOSETI
Grandmaster, master and slave are necessary in White Rabbit network. We use White Rabbit Switch(WRS) and White Rabbit PTP Core(WRPC) in PANOSETI project for precise timing and frequency distribution.  
* WRS  
  WRS is working as grandmaster and master in PANOSETI project. It is from [Seven Solutions](https://sevensols.com/). WRS is the first commercial available device developed with the White Rabbit (WR) Technology. It distributes Time and Frequency within a sub-nanosecond accuracy to thousands of nodes through standard optical fiber over Metro Area network distances. It also works as a basic data switch. It is the basic element for scientists and technologists looking for experimenting with WR technology and to evaluate features like deterministic time transfer or dynamical self-calibration of optical fiber links. More information and documents about WRS can be found [here](https://sevensols.com/wr-switch/).

* WRPC  
  WRPC is not a real product, but an IP core. We embedded this IP core in the PANOSETI firmware, which is working on the quadrant board(quabo). Thefore, the quabo is not only a data acquisition board in the PANOSETI network, but also a end point in White Rabbit network. More information about WRPC can be found on [WR wiki](https://ohwr.org/projects/wr-cores/wiki/wrpc-core).  
  If you don't want to embedded WRPC into your firmware, you can also get some commercial WR endpoint products from SevenSolutions, such as [WR-LEN](https://sevensols.com/home/timing-products/wr-len/).