Layer 3- Routers
* Transfer packets between networks (Broadcast domains)
* IP networks use the Net ID portion of the IP to identify the specific network
* Inspect the layer 3 header of packets, makes decisions based on the IP Network address info in the packet. Forwards to next router.
* Builds tables of network IDs and the IP of the next router in that direction
* Does not need to know the path, just next router

Routing Tables

How are the built
* Direct connection: Automatically added to table
* Static: Manually typed in (Does not scale well)
* Dynamic: Uses protocols to get routing info from neighboring routers

Needs to know:
* Network address
* Subnet mask: How many bits are in the network ID
* Next hop: IP address of a neighboring router so it can send the packet along
* Interface: Which of the routers own physical interfaces it can send the packet out of to reach the next hop

Default route / gateway of last resort
* If the destination isn't in their table, sends to default route
* Usually the ISP
