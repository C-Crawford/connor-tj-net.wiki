IGP (Interior Gateway Protocol) is used to refer to the process running on routers inside an
organization’s network
* Current wide-use IGPs:
* * RIPv2
* * OSPF
* * ISIS
* Dynamic IGP types:
* * RIP v2
* * * Router sends out broadcasts / multicasts with their routing table. Other routers listen, update their tables accordingly.
* * * Routing preference is based on least hops
* * * Good for smaller networks, but very noisy. Every router broadcasts their table every 60-30 seconds.
* * Link-State IGPs (OSPF (Open Shortest Path First))
* * * More popular
* * * Routers figure out their neighbors via Hellos and Link-State updates
* * * Uses more advanced route-selection method; bandwidth rather than hops

EGP (Exterior Gateway Protocol) is used to refer to the process running between routers bordering
directly connected ISP networks
* * Current wide-use EGPs:
* * BGP (Border Gateway Protocol)
* EGP is needed for:
* * Scales better
* * Hierarchy
* * More streamlined
* * Limited scope of failure
* * Define admin boundaries
* * Policies
* * Merge organizations / multiple IGPs