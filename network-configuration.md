# Network Configuration
<img width="80%" height="auto" alt="Palomar-network-topology" src="https://github.com/user-attachments/assets/91c3e67f-5b86-4f16-808b-fca936a70d01" />

For now, we have four sites setup at Palomar. We can access to these four sites through the head node at P200. 
# Head node
The IP address of the head node is `10.200.146.1`.  We can access the following devices deployed at the four sites:
* Telescope
* Ethernet Controlled Power Strip 
* Data Acquisition Node (Daq Node)
* WebCam
* RPI for Mount Control
* Dome Controller  

All of these network devices are behind a router setup at each site, so we are using `port forwarding` technique here, which means each device are accessible through the same IP, but different ports:
* Telescope
  * Quabo0
    * cmd: 60000
    * reboot: 69
  * Quabo1
    * cmd: 60001
    * reboot: 60004
  * Quabo2
    * cmd: 60002
    * reboot: 60005
  * Quabo3
    * cmd: 60003
    * reboot: 60006
* Ethernet Controlled Power Strip: 80 (default http port)
* Data Acquisition Node
  * SSH: 22 (default ssh port)
  * VNC: 5901
* WebCam: 8080
* RPI for Mount control
  * SSH: 5922
  * VNC: 5900
  * WEB-VNC: 6080
* Dome Controller: 8081

**Note:** The telescope related port numbers and the daq node ssh port numbers are used in the [`network_config.json`](https://github.com/panoseti/panoseti/blob/master/control/configs/network_config.json).

# Daq Nodes
## Panoseti-Gattini
The IP address of the Gattini site is `10.200.146.11` (hostname: `panoseti-gattini`).  
All of the devices behind the router have a subnet IP address:
* Telescopes
  * Quabo0: 192.168.3.248
  * Quabo1: 192.168.3.249
  * Quabo2: 192.168.3.250
  * Quabo3: 192.168.3.251
* Ethernet Controlled Power Strip: 192.168.0.2
* WebCam: 192.168.0.3
* RPI for Mount Control: 192.168.0.182
* Dome Control: Palomar-Dome-Cotroller 
* Daq Node: **192.168.0.4**

## Panoseti-Winter
The IP address of the Gattini site is `10.200.146.12` (hostname: `panoseti-winter`).  
All of the devices behind the router have a subnet IP address:
* Telescopes
  * Quabo0: 192.168.3.244
  * Quabo1: 192.168.3.245
  * Quabo2: 192.168.3.246
  * Quabo3: 192.168.3.247
* Ethernet Controlled Power Strip: 192.168.0.2
* WebCam: 192.168.0.3
* RPI for Mount Control: 192.168.0.5
* Dome Control: 192.168.0.7
* Daq Node: **192.168.0.6**

## Panoseti-Fern
The IP address of the Gattini site is `10.200.146.13` (hostname: `panoseti-fern`).  
All of the devices behind the router have a subnet IP address:
* Telescopes
  * Quabo0: 192.168.3.240
  * Quabo1: 192.168.3.241
  * Quabo2: 192.168.3.242
  * Quabo3: 192.168.3.243
* Ethernet Controlled Power Strip: 192.168.0.2
* WebCam: 192.168.0.3
* RPI for Mount Control: 192.168.0.5
* Dome Control: 192.168.0.7
* Daq Node: **192.168.0.9**


## Panoseti-PTI
The IP address of the Gattini site is `10.200.146.14` (hostname: `panoseti-pti`).  
All of the devices behind the router have a subnet IP address:
* Telescopes
  * Quabo0: 192.168.3.232
  * Quabo1: 192.168.3.233
  * Quabo2: 192.168.3.234
  * Quabo3: 192.168.3.235
* Ethernet Controlled Power Strip: 192.168.0.2
* WebCam: 192.168.0.3
* RPI for Mount Control: 192.168.0.5
* Dome Control: 192.168.0.7
* Daq Node: **192.168.0.8**

## Panoseti-Antler
The IP address of the Gattini site is `10.200.146.15` (hostname: `panoseti-antler`).  
All of the devices behind the router have a subnet IP address:
* Telescopes
  * Quabo0: 192.168.3.224
  * Quabo1: 192.168.3.225
  * Quabo2: 192.168.3.226
  * Quabo3: 192.168.3.227
* Ethernet Controlled Power Strip: 192.168.0.2
* WebCam: 192.168.0.3
* RPI for Mount Control: 192.168.0.5
* Dome Control: 192.168.0.7
* Daq Node: **192.168.0.10**

**Note:** 
1. The Daq Node IP should be used in the [`daq_config.json`](https://github.com/panoseti/panoseti/blob/master/control/configs/daq_config.json).
2. The Telescope IP should be used in the [`obs_config.json`](https://github.com/panoseti/panoseti/blob/master/control/configs/obs_config.json).


