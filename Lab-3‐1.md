Summary: Used wireshark on Kali VM to observe ARP packets.

Useful Things:
* Certain sources can be filtered out in Wireshark via the use of "eth.src != 00:00:5e:00:01:ca". Replace MAC address with the sources. Useful when looking for ARP packets because ARP packets tend to get spammed by the default gateway.

Problems:
* Flushing the arp cache via either method didn't seem to do anything.
* Computer spammed arp packets all the time, whether I was actively doing anything or not, making it difficult to discern what I should be looking for.
* I don't think I did this lab correctly, but I'm not sure what I did wrong, so I don't know where to begin research into correcting it.

Questions in doc.