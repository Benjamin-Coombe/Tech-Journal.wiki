* **Topologies**: Star, Bus, Mesh, Ring
* **MAC Address**: First 24 bits are the OUI or Organizationally Unique Identifier and the last 24 bits form a serial number
First 3 groups are OUI last 3 are serial
* **ipconfig -a** or **ipconfig /all** shows IP address and MAC address

***

*  **OSI models**
1. **Physical**: The physical layer is responsible for the physical cable or wireless connection between network nodes (IE. Ethernet cable)
2. **Data Link**: The data link layer establishes and terminates a connection between two physically-connected nodes on a network. It breaks up packets into frames and sends them from source to destination  (IE. Hub, Switch)
3. **Network**:  One is breaking up segments into network packets, and reassembling the packets on the receiving end. The other is routing packets by discovering the best path across a physical network. (IE. Router)
4. **Transport**: takes data transferred in the session layer and breaks it into “segments” on the transmitting end. It is responsible for reassembling the segments on the receiving end, turning it back into data that can be used by the session layer. The transport layer carries out flow control, sending data at a rate that matches the connection speed of the receiving device, and error control, checking if data was received incorrectly and if not, requesting it again.

***
**Broadcast Domain**: Broadcast messages from hosts are sent to every port in their broadcast domain, thus hosts inside a broadcast domain can reach each other directly

**Default Gateway**: A default gateway is a node that enables a connection between networks in order to allow machines on other networks to communicate. The 'default' part of the terminology relates to the fact it is often the first and default route taken. 

**ARP**: a procedure for mapping a dynamic IP address to a MAC address in a local area network

**IPv4**: The IPv4 address is a 32-bit number that uniquely identifies a network interface on a machine. An IPv4 address is typically written in decimal digits, formatted as four 8-bit fields that are separated by periods. Each 8-bit field represents a byte of the IPv4 address.

**Subnet Mask**: A subnet mask is a 32-bit number created by setting host bits to all 0s and setting network bits to all 1s. In this way, the subnet mask separates the IP address into the network and host addresses. This shares the same IP address of the network but a different subnet address

**Reserved IP Addresses** [Reserved IP Addresses](https://en.wikipedia.org/wiki/Reserved_IP_addresses)




[Subnet mask cheat sheat](https://www.aelius.com/njh/subnet_sheet.html)