* In this lab we configured DHCP for our domain, dhcp automatically assigns IP addresses to devices that connect to the network

* Start ssh-ing into DHCP01 from AD01 instead of directly interacting with it. [https://www.linux.com/training-tutorials/understanding-and-using-systemd/](systemctl) is how you start stop and look at the status of a program

* Remember passwords or write them down. For whatever reason logs were not created of wks01's DHCP information

* DHCP discover: The DHCP client broadcasts a DHCPDISCOVER message on the network   A DHCP client may also request its last known IP address. If the client is still connected to the network the server can grant the request. This is basically the client asking for an IP address

*DHCPDISCOVER:DHCP server reserves an IP address for the client and makes a lease offer by sending a DHCPOFFER message to the client. This message contains the client's MAC address, the IP address that the server is offering, the subnet mask, the lease duration, and the IP address of the DHCP server making the offer. This is the server offering the client an IP address.

* DHCPREQUEST: In response to the DHCP offer, the client replies with a DHCPREQUEST message, broadcast to the server,[a] requesting the offered address. A client can receive DHCP offers from multiple servers, but it will accept only one DHCP offer. Before claiming an IP address, the client will broadcast an ARP request, in order to find if there is another host present in the network with the proposed IP address. If there is no reply, this address does not conflict with that of another host, so it is free to be used. This is the client accepting the IP address

