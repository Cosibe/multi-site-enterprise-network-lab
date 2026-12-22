# Multi-Site Enterprise Network Lab



**Project Overview**



This project documents the design, configuration, implementation and troubleshooting of a simulated enterprise network connecting two geographical locations: New York and Boston.

The network was initially developed using Cisco Packet Tracer, with the objective of applying theoretical networking concepts to a practical, functioning network environment.

The project originated from a Variable Length Subnet Masking (VLSM) exercise and was expanded into a complete networking laboratory.

Technologies and Concepts

•       Variable Length Subnet Masking (VLSM)

•       IPv4 addressing and subnet allocation

•       Virtual Local Area Networks (VLANs)

•       IEEE 802.1Q trunking

•       Inter-VLAN routing

•       Serial WAN connectivity

•       Static routing

•       Network troubleshooting

•       End-to-end connectivity verification

Project Implementations

Phase 1: Cisco Packet Tracer

Status: Completed

The network was successfully configured using static routing, with verified connectivity between New York and Boston.

Phase 2: GNS3

Status: Planned

A future implementation will recreate the network using virtual networking devices and Open Shortest Path First (OSPF) dynamic routing.

The objective is to compare static and dynamic routing approaches while developing practical network engineering skills.





**Network Addressing and VLSM Design**



**Addressing Overview**



The network was designed using the IPv4 address block 200.15.10.0/24.



Variable Length Subnet Masking (VLSM) was implemented to allocate appropriately sized subnets to the four departmental networks and the point-to-point WAN connection.



The largest departmental networks were allocated first to minimise address wastage and prevent overlapping subnets.



**VLSM Allocation Table**



|**Location**|**Department**|**Network Address**|**Subnet Mask**|**Usable Host Range**|**Broadcast**|
|-|-|-|-|-|-|
|New York|Engineering|200.15.10.0/27|255.255.255.224|200.15.10.1 - 200.15.10.30|200.15.10.31|
|Boston|Engineering|200.15.10.32/27|255.255.255.224|200.15.10.33 - 200.15.10.62|200.15.10.63|
|New York|Sales|200.15.10.64/28|255.255.255.240|200.15.10.65 - 200.15.10.78|200.15.10.79|
|Boston|Sales|200.15.10.80/28|255.255.255.240|200.15.10.81 - 200.15.10.94|200.15.10.95|
|WAN|New York - Boston|200.15.10.96/30|255.255.255.252|200.15.10.97 - 200.15.10.98|200.15.10.99|





Default Gateway Allocation



The first usable IP address in each departmental subnet was assigned to its corresponding router interface.



|**Location**|**Department**|**Default Gateway**|**Subnet Mask**|
|-|-|-|-|
|New York|Engineering|200.15.10.1|255.255.255.224|
|New York|Sales|200.15.10.65|255.255.255.240|
|Boston|Engineering|200.15.10.33|255.255.255.224|
|Boston|Sales|200.15.10.81|255.255.255.240|





WAN Addressing



The point-to-point serial WAN connection was configured using a /30 subnet.



|**Device**|**Interface IP Address**|**Subnet Mask**|
|-|-|-|
|New York Router|200.15.10.97|255.255.255.252|
|Boston Router|200.15.10.98|255.255.255.252|



**WAN Network:** 200.15.10.96/30

**Broadcast Address**: 200.15.10.99



This allocation provides two usable host addresses, sufficient for the point-to-point connection.



**Design Considerations**



* Subnets were allocated according to departmental addressing requirements.
* Larger networks were assigned before smaller networks.
* Each subnet has a unique, non-overlapping address range.
* The /30 WAN subnet provides two usable addresses for the router-to-router connection.
* The addressing plan allows the routers to identify directly connected networks and forward traffic between sites using static routes.

