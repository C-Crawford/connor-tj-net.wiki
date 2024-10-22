Routing tables are necessary for routers to route

Routing tables need:
* Network address (of the network / subnet)
* Subnet mask (of the network / subnet)
* Next hop: IP address of a neighboring router so it can send the packet along
* * OR: if directly connected to the network, no next hop is necessary
* Interface: Which of the router's physical ports it can send the packet out of to reach the next hop

Routing tables can optionally have:
* Distance (How many hops to the network)
* Preferences (If multiple next hops are available)

Each subnet gets its own network table

ex:

![image](https://github.com/user-attachments/assets/35e725f6-352c-440a-b1dd-68ce95a476ec)
