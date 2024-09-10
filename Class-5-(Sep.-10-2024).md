* Devices on a LAN can only connect NIC-to-NIC
* NICs will only pay attention to packets with its own MAC address as the destination MAC,
* OR layer 2 broadcasts with all FFs in the destination MAC

---

Hubs:
* "Dumb" Layer 1 devices
* Don't care about addresses, just send all packets they receive to all active ports
* Up to the individual device's NICs to accept or discard packets
* Uncommon in modern LANs, nearly obsolete

Switched Star Topology
* Switches connect devices and other switches
* Switches are Layer 2 devices who know what MAC addresses are and can inspect packets based on MAC addressing
* Keep track of which MAC addresses are connected to which port, and send packets only to devices that need it
* Use CAM / MAC / Lookup table (all the same thing, just different names)
* Tables are built just by watching which packets come from which ports; Switches act like hubs until they learn better
* If a switch doesn't know a MAC destination, it "floods", broadcasting the packets to all ports
* Full-Duplex interfaces allow them to send and receive packets at the same time, with no collisions

---

ARP: Address Resolution Protocol
* Allows computers to find each other's MAC addresses
* ARP is basically a phone book for MAC addresses

1: Finder sends a broadcast to MAC FF:FF:FF:FF:FF:FF:FF, asking who uses an IP address

2: Whoever has that IP address then responds with their MAC address. All other devices ignore the packet.

3: The Finder then stores the MAC in ARP Cache

* On a new network, the device will send an ARP request to the default gateway
* ARP will begin to cause problems with more than a few thousand hosts, which is why networks are segmented