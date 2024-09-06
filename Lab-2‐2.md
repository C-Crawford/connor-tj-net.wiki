Summary: We used Wireshark to ping the default gateway and timeslive, then analyzed the packets to learn some MAC and IP addresses.

* A MAC address is an address physically added to the NIC by the manufacturer. It's made up of 6 hexadecimal bytes.
* You can get a MAC address with ipconfig / all, or by pinging the site and looking at the packet destinations.
* Wireshark is a packet tracer. You use it by opening it up, choosing a target, and clicking start.
* You can find a protocol in Wireshark by using it, then filtering for the protocol you want.