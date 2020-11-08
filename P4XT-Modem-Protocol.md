## Introduction
The P4XT Modem Protocol provides the means to interface with a P4XT digital satellite modem through IP. The protocol provides means to transfer uplink data for transmission, downlink data as received, and control of the device. These are all carried via UDP through a local loopback or LAN. 

## Controls
Controls for an earth station consist of controls for the modem as well as controls for additional devices including frequency converters, amplifiers, positioners, and other devices. The following lists the types of data that will require control. Note that not all earth station configurations will utilize all device types or all parameters.  
### Positioners
* Azimuth
* Elevation
* Feed Rotation
### Modem
* Feed Selection
* Output Power Level
* Output Frequency
* Output Filter Bandwidth
### BUC
* LO Frequency
* Output Gain
### LNB
* LO Frequency
* Polarization
## Simulation
The identical P4XT Modem protocol is supported by real hardware earth station modem and related devices OR by a simulator. This allow all upper layer software to be developed independent of the real hardware modem, transponder, and satellite. A simulator can handle all aspects of the earth station including pointing, frequency, power levels, etc. A simulator will be configured separately with respect to the simulation. This allows the simulator to accomodate pointing errors, BER, and other impairments. Note that the packet timing for most individual simulator instances will be different based on the simulated slant range of the station to the satellite. 
### Downlink Simulation
The simulator receives BBFRAMES from the simulated satellite through the internet. These are encapuslated in UDP. The simulator delays the packets based on the timing and then transfers the BBFRAME on the local network. 
### Uplink Simulation
The uplink transports uplink digital frames. These are delivered to the Modem as UDP packets encapsulated in a protocol that transports the Data Link Layer. This is typically fixed frames at an isochronous rate of 25 packets per second that are transported by the modem after coding and modulation. The DLC layer is indepenent of the physical layer (PHY) that performs the actual transport of the payload bits by adding coding, modulation, and encpasulation for scrambling and synchornization. The payload formats are defined in the layer two specifications. Any Layer 1 PHY can be used to transport this payload from earth station to satellite receiver. Provisionally, the payloads will consist of two bits of label and Nx4 Bytes of data per 40ms frame. For example, a 2400bps uplink channel will transport 96 bits of payload plus a 2 bit label every 40ms. Provisionally, the 2 bit label allows a frame to be distinguish as relay or control and as primary or secondary. Primary and secondary, for example, can be used to distinguish between active voice and data stuffed into silence intervals. Control frames are used for communication with the control entity in the receiver. Relay frames are passed through unmodified from the downlink. 


