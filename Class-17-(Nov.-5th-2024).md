VLANS
* Virtual Lans
* They make a number of devices act like they're wired to the same LAN, despite not being so
* Help logically separate PCs to keep networks consistent
* Define broadcast domains in a layer 2 network
* Typically bounded by routers
* Traffic cant pass directly to another VLAN via broadcast domain. To connect two VLANS, you must use routers or layer 3 switches. (Route it)

Trunks:
* Trunk ports allow multiple VLANs to span across switches.
* Trunk ports tag packets with the VLAN id number, and will only send those packets to VLANs with that id number.