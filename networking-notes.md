# Computer networks: practical notes

What I learned in the first five labs.

## Networking devices and cables
I learned about basic networking devices, including switches, routers and hubs. I also learned about twisted-pair, coaxial and fibre-optic cables. I understood which connections require straight-through cables and which use crossover cables, such as connecting two PCs directly.

## IP and MAC addresses
I learned the difference between IP and MAC addresses, static and dynamic IP addresses, and public and private IP addresses. I understood that NAT translates addresses between networks. This lab also introduced checking a computer's network information and finding the IP address associated with a website.

## Network commands and Packet Tracer
I learned how to place devices, select cables and assign IP addresses in Cisco Packet Tracer. I understood how to connect two PCs and test their connection using ping. I also learned the purposes of commands such as `ipconfig`, `hostname`, `tracert`, `netstat`, `arp -a` and `nslookup`.

## Router and switch configuration
I learned the steps for configuring a router's hostname, passwords and interface addresses. I understood that `no shutdown` enables an interface and that `copy running-config startup-config` saves its configuration. I also learned how to connect PCs through a switch, assign ports to VLAN 99 and configure a switch management address.

## DHCP server
I worked on setting up a DHCP network containing a switch, a server, three PCs and three laptops. I configured the server with a static address and prepared a DHCP pool for automatic client addressing. I understood that DHCP can provide an IP address, subnet mask, default gateway and DNS information. During testing, the client reported a failed DHCP request, so automatic address assignment still needs troubleshooting.
