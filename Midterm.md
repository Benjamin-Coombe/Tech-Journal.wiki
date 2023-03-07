* **Topologies**: Star, Bus, Mesh, Ring
* **MAC Address**: First 24 bits are the OUI or Organizationally Unique Identifier and the last 24 bits form a serial number
First 3 groups are OUI last 3 are serial
* **ipconfig -a** or **ipconfig /all** shows IP address and MAC address

***

*  **OSI models**
1. Physical: The physical layer is responsible for the physical cable or wireless connection between network nodes (IE. Ethernet cable)
2. Data Link: The data link layer establishes and terminates a connection between two physically-connected nodes on a network. It breaks up packets into frames and sends them from source to destination  (IE. Hub, Switch)
3. Network:  One is breaking up segments into network packets, and reassembling the packets on the receiving end. The other is routing packets by discovering the best path across a physical network. (IE. Router)
4. Transport: takes data transferred in the session layer and breaks it into “segments” on the transmitting end. It is responsible for reassembling the segments on the receiving end, turning it back into data that can be used by the session layer. The transport layer carries out flow control, sending data at a rate that matches the connection speed of the receiving device, and error control, checking if data was received incorrectly and if not, requesting it again.

***
**Broadcast Domain**: Broadcast messages from hosts are sent to every port in their broadcast domain, thus hosts inside a broadcast domain can reach each other directly

[Subnet mask cheat sheat](https://www.aelius.com/njh/subnet_sheet.html)