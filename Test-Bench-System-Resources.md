## Introduction
This page describes the various system resources associated with the Hardware Test Benches. 
## System Configuration
System resources for the east and west testbenches are provided through a high performance physical machine at each location that is able to simultanously support multiple virtual machines. Each of these virtual machines has access to various resources through the hypervisor. These resources include LANs, USB 2 and USB 3 devices, and PCIe devices. Each machine supports two 10Ge LANs from which multiple 1G, 2.5g, and 5g LANs can be derived through the attached VLAN switch. Additional physical LAN ports may be configured from USB Resources. 
## Resources
### CPU Cores
Each physical machine has a Ryzen 3 Threadripper 3970 that provides 32 cores with 64 threads and 88 PCIe4 lanes. 2 Cores are dedicated to the hypervisor and 2 more are reserved for administrative uses. This leaves 28 cores and 56 threads available for virtual machines.  
### Memory
256GB of RAM is available for allocation to VMs. Multiple VM's with 32GB to 64GB can be running at the same time.
### PCI Devices
The mobo distributes 48 PCIe4 lanes to four physical slots. The other PCIe4 lanes are distributed to M2 slots, USB 3.1, and other Mobo resources. The system is configured with 2X 8Lane and 2X 16Lane PCIe Busses all supporting PCIe4. One is reserved for the hypervisor. The device(s) in each slot may assigned to a single VM at a time. (Note, there can be multiple PCI devices in the slot)
`Note: In the future the 8 and 16 Lane Slots may be split into multiple small slots (e.g.4X 4Lane) in an external chassis`
## Disk
### SSD
The system provides two 1TB high speed PCIe4 SSDs that support NVMe. Generally, 1 provides storage resource to the hypervisor and VM's. The other is available to support very high speed IO for high data rate IQ recording and playback. It is possible to assign the SSD to a VM. 
### ROTATING MEDIA
The system provides 4X 16TB AI/Surveillance drives. These drives are optimized for real time AI Surveillance which has requirements similar to IQ Record and Playback. In some cases up to 3 drives may be dedicated to a particular VM. Generally, such use cases are rare and are used primarily to support verification and validation activities.
## USB Resources
Individual USB Devices can be virtualized and allocated to a virtual machine. This allows, for example, a JTAG programmer device to be allocated to any virtual machine on demand. A device may only be allocated to one device as a time.   
## VM's
All accessible services are provided through VM's. VM's are typically Centos8 machines but may alternatively be any flavor of Linux or Windows 10. VM's have have installed licensed software e.g. Vivado. Generally the VM's will be created to support various use cases e.g. FPGA development or GNU Radio, Simulation, or other activity. Most VM's will support multiple users. VM's can be accessed through SSH, VNC, or RDP as appropriate. 
### VM Staging
VM's generally run as required by development activities. Depending on the type of VM, staging may be required e.g. moving storage between rotating and SSD media. 
### VM Networking
VM's may have multiple network interfaces at 1GB or high speeds. These may be on the same or different network segments. Muliple VM's may be simultaneously running with access to the smae network segments. 
## Connectivity
Local Network Resources provide connectivity up to the 10GbE level. Test equipment LAN interfaces generally operate on the same network segement. VM's may have a address on that segment or be routed from another segment depending on need. For example, a Vivado user may be testing code on a development board with a particular configuration of test equipment connected to equipment e.g. a spectrum anazlyer to monitor the output. The developer will load the FPGA image through a connected JTAG, setup the SA via LXI through a script, and capture the SA screen.
## Remote Operation
In general, the user of a VM requires connectivity to the network infrastructure through the public internet. This can be direct access through a NAT'd port on the public internet, or VPN access that establishes a presence on the local network segment. In most cases SSH is used for both shell access and tunnelling of other ports on the machine e.g. VNC,RDP, POSTGRESQL, etc. All VM's are setup using public/private key pairs. Administrators create users on each VM as required and install the publics keys of authorized developers when their accounts are created on the machines. Whenever a particular VM is running, SSH to all authorized users will be available through the network.   


