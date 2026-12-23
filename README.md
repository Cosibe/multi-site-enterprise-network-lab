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







**VLAN Configuration and Inter-VLAN Routing**



**Overview**



The network consists of two geographical locations, New York and Boston, each containing Sales and Engineering departments.



VLANs were implemented to logically separate departmental traffic and create independent Layer 2 broadcast domains.



Cisco Catalyst 2960 switches were used for Layer 2 connectivity, while Cisco 2811 routers provided Layer 3 routing between departmental networks.



**VLAN Allocation**



|**VLAN ID**|**VLAN Name**|**Department**|**Purpose**|
|-|-|-|-|
|10|SALES-YORK|SALES-NEW-YORK|To provide Logical Separation for Sales in New York|
|20|ENGINEERING-YORK|ENGINEERING-NEW-YORK|To provide Logical Separation for Engineering in New York|
|30|SALES-BOSTON|SALES-BOSTON|To provide Logical Separation for Sales in Boston|
|40|ENGINEERING-YORK|ENGINEERING-YORK|To provide Logical Separation for Engineering in Boston|





The VLAN IDs were reused at both locations, while each site maintained its own unique IP subnets.



Switch Configuration



The following commands demonstrate the VLAN configuration performed on the Cisco Catalyst 2960 switches.



**Creating VLAN 10:**



* Enter global configuration mode.
* Create VLAN 10.
* Assign the name SALES.



**Creating VLAN 20:**



* Enter global configuration mode.
* Create VLAN 20.
* Assign the name ENGINEERING.



**Creating VLAN 30:**



* Enter global configuration mode.
* Create VLAN 30.
* Assign the name SALES



**Creating VLAN 40:**



* Enter global configuration mode.
* Create VLAN 40.
* Assign the name ENGINEERING





**Access Port Configuration**



Switch ports connected to departmental computers were configured as access ports.



Each access port was assigned to the VLAN corresponding to its department.



Sales devices were assigned to VLAN 10 and VLAN 30 respectively.

Engineering devices were assigned to VLAN 20 and 40 respectively.

Access ports carry traffic for their assigned data VLAN.



**Trunk Port Configuration**



The switch interfaces connecting to the routers were configured as IEEE 802.1Q trunk ports.



Trunking enables VLAN-tagged traffic to travel between switches and router sub-interfaces.



The trunk ports were configured to support the VLANs required by their respective departmental connections.



**Inter-VLAN Routing**



Inter-VLAN routing was implemented using router sub-interfaces.



Each departmental router sub-interface was configured with:



An IEEE 802.1Q VLAN identifier.

An IPv4 address.

The appropriate subnet mask.

An operational parent physical interface.

The router interfaces acted as default gateways for their respective departmental networks.



**Verification**



Connectivity testing confirmed that:



New York Sales could communicate with New York Engineering.

Boston Sales could communicate with Boston Engineering.

Departmental computers could reach their configured default gateways.

As well as Departments in New York could communicate with Departments in Boston and vice versa.

These results demonstrated successful local inter-VLAN communication at both sites.



**Router Configuration**



**New York Router**



The New York router provides inter-VLAN routing between the Sales and Engineering departments and WAN connectivity to the Boston site.



The router uses IEEE 802.1Q sub-interfaces to process VLAN-tagged traffic received from the departmental switches.



**Interface Configuration**



**Sales: VLAN 10**

* Physical interface: FastEthernet0/0
* Sub-interface: FastEthernet0/0.10
* VLAN encapsulation: 802.1Q VLAN 10
* Gateway: 200.15.10.65/28
* Description: SALES



**Engineering: VLAN 20**

* Physical interface: FastEthernet0/1
* Sub-interface: FastEthernet0/1.20
* VLAN encapsulation: 802.1Q VLAN 20
* Gateway: 200.15.10.1/27
* Description: ENGINEERING



**WAN Connection**

* Interface: Serial0/3/0
* IP address: 200.15.10.97/30
* Remote router: Boston
* Remote WAN address: 200.15.10.98



**Static Routing**

Static routes were configured to enable communication with Boston's departmental networks.



|**Destination Network**|**Subnet Mask**|**Next-Hop Address**|
|-|-|-|
|200.15.10.32|255.255.255.224|200.15.10.98|
|200.15.10.80|255.255.255.240|200.15.10.98|



These routes direct traffic destined for Boston Engineering and Boston Sales towards the Boston router's WAN interface.



**Verification**



The following tests were completed successfully:



* New York Sales to New York Engineering.
* New York router to Boston router.
* New York departmental networks to Boston departmental networks.



The successful tests confirmed local inter-VLAN routing and connectivity across the WAN.



**Boston Router**



The Boston router provides inter-VLAN routing between the Sales and Engineering departments and WAN connectivity to the New York site.



The router uses IEEE 802.1Q sub-interfaces to process VLAN-tagged traffic received from the departmental switches.



**Interface Configuration**



**Sales: VLAN 30**

* Physical interface: FastEthernet0/0
* Sub-interface: FastEthernet0/0.30
* VLAN encapsulation: 802.1Q VLAN 30
* Gateway: 200.15.10.81/28
* Description: SALES-BOSTON



**Engineering: VLAN 40**

* Physical interface: FastEthernet0/1
* Sub-interface: FastEthernet0/1.40
* VLAN encapsulation: 802.1Q VLAN 40
* Gateway: 200.15.10.33/27
* Description: ENGINEERING-BOSTON



**WAN Connection**

* Interface: Serial0/3/0
* IP address: 200.15.10.98/30
* Remote router: New York
* Remote WAN address: 200.15.10.97
* Clock rate: 2,000,000 bits per second



**Static Routing**

Static routes were configured to enable communication with New York's departmental networks.



|**Destination Network**|**Subnet Mask**|**Next-Hop Address**|
|-|-|-|
|200.15.10.0|255.255.255.224|200.15.10.97|
|200.15.10.64|255.255.255.240|200.15.10.97|



These routes direct traffic destined for New York Engineering and New York Sales towards the New York router's WAN interface.



**Verification**

The following tests were completed successfully:

* Boston Sales to Boston Engineering.
* Boston router to New York router.
* Boston departmental networks to New York departmental networks.



The successful tests confirmed local inter-VLAN routing and connectivity across the WAN.





**Network Troubleshooting and Problem Resolution**

During implementation, several configuration issues were encountered and resolved using a systematic troubleshooting approach.

The troubleshooting process involved examining interface status, verifying IP addressing, inspecting routing tables and using Cisco Packet Tracer Simulation Mode to trace packet behaviour.



**Case Study 1: New York Engineering Connectivity Failure**



**Problem**

New York Sales could successfully communicate with its default gateway, but New York Engineering could not reach its gateway at 200.15.10.1.



**Investigation**

The following troubleshooting activities were performed:



1. Examined the network topology to identify the physical connections.
2. Checked router interface status using show ip interface brief.
3. Compared the configured router sub-interfaces against the physical switch connections.
4. Identified a mismatch between the Engineering switch connection and its router sub-interface.



**Root Cause**

The Engineering switch was physically connected to FastEthernet0/1 on the New York router.

However, VLAN 20 had initially been configured under FastEthernet0/0.20.

This meant that Engineering's VLAN traffic was associated with the incorrect physical router interface.



**Resolution**

The incorrect sub-interface was removed, and VLAN 20 was configured under FastEthernet0/1.20.

The correct IP address, subnet mask and IEEE 802.1Q encapsulation were applied.



**Result**

* Engineering successfully pinged its default gateway.
* Sales and Engineering successfully communicated through the router.
* Inter-VLAN routing was confirmed operational.



**Lesson Learned**

Correct VLAN configuration and IP addressing are insufficient if the logical sub-interface is associated with the wrong physical connection.

Physical topology and logical interface configuration must be verified together.



**Case Study 2: New York–Boston WAN Connectivity Failure**



**Problem**

After configuring the serial WAN connection, the New York and Boston routers were unable to communicate using ICMP.

Both serial interfaces reported an operational status of up/up.



**Investigation**

The following troubleshooting activities were performed:



1. Verified serial interface status using show ip interface brief.
2. Examined routing information using show ip route.
3. Inspected serial interface statistics and encapsulation.
4. Used Packet Tracer Simulation Mode to investigate packet forwarding failures.
5. Compared the configured WAN IP addresses against the VLSM addressing plan.



**Root Cause**

Boston's serial interface was initially configured with an incorrect IP address:

* Incorrect: 200.25.10.98
* Correct: 200.15.10.98

The incorrect second octet placed Boston's interface in a different IPv4 network from New York's WAN interface.



Although the serial connection was operational at Layers 1 and 2, Layer 3 communication failed because of the addressing mismatch.



**Resolution**

Boston's serial interface IP address was corrected to 200.15.10.98 with a subnet mask of 255.255.255.252.



**Result**

* Boston successfully pinged New York's WAN interface.
* New York and Boston established IP connectivity.
* Static routing was subsequently configured to enable communication between the departmental networks.



**Lesson Learned**

An interface displaying up/up does not guarantee correct Layer 3 connectivity.



Physical connectivity, data-link status and IP addressing must be investigated independently.



**Troubleshooting Methodology**

The project reinforced the importance of a structured troubleshooting process:



1. Identify the symptoms.
2. Examine the physical and logical topology.
3. Verify interface status.
4. Check IP addresses and subnet masks.
5. Inspect routing tables.
6. Trace packet behaviour.
7. Identify the root cause.
8. Apply the necessary correction.
9. Retest connectivity.



This approach helped resolve configuration issues without unnecessarily rebuilding the network.



**Network Topology**

The network topology consists of two enterprise locations, New York and Boston.

Each location contains:

* One Cisco 2811 router.
* Two Cisco Catalyst 2960 switches.
* Separate Sales and Engineering departmental networks.



The two locations are connected using a point-to-point serial WAN connection.

The topology was designed and implemented using Cisco Packet Tracer.



![Network Topology Screen-shot](images/network-topology.png)


**Network Connectivity Verification**

**Inter-Site Connectivity Test**
A connectivity test was performed from a New York Sales computer to a Boston Engineering computer.
The test was conducted using ICMP echo requests in Cisco Packet Tracer.

**Test Details**

|**Parameter**|**Value**|
|-|-|
|Source|New York Sales|
|Destination|Boston Engineering|
|Routing Method|Static Routing|
|WAN Connection|Serial Point-to-point|
|Test Result|Successful|

The successful ICMP test confirmed that traffic could traverse the departmental VLAN, reach the local router, cross the WAN connection and reach the remote departmental network.

Connectivity Evidence

![Successful Ping from NY sales to Boston Engineering](images/NY-Sales-Boston-Engineering.png)

Verification Summary

The following connectivity tests were successfully completed:

*New York Sales to New York Engineering.
*Boston Sales to Boston Engineering.
*New York router to Boston router.
*New York Sales to Boston Engineering.
*Inter-site communication between departmental networks.

These results demonstrate that the configured VLANs, router sub-interfaces, WAN addressing and static routes support end-to-end communication.

Routing Table Verification

The routing tables of both routers were examined using the Cisco IOS show ip route command.

The verification confirmed that each router maintained directly connected routes for its local departmental networks and the WAN connection.

Static routes were also present, providing connectivity to the remote site's departmental networks.

New York Routing Table

![New York Routing Table](images/NY-Routing-Table.png)

Boston Routing Table

![Boston Routing Table](images/Boston-Routing-Table.png)

**Routing Verification Results**

|**Verification Item**|**New York**|**Boston**|
|-|-|-|
|Local departmental routes|Verified|Verified|
|WAN Network route|Verified|Verified|
|Static routes to remote networks|Verified|Verified|
|Inter-site connectivity|Successful|Successful|

The routing tables and connectivity tests confirmed that both routers had
necessary routing information to support communication between New York and Boston.

**Project Results and Lessons Learned**

**Project Results**
The New York–Boston Enterprise Network Lab was successfully designed, configured and tested using Cisco Packet Tracer.

The project began as a Variable Length Subnet Masking (VLSM) exercise and was expanded into a functioning two-site enterprise network.

The completed implementation consists of:
*Two Cisco 2811 routers.
*Four Cisco Catalyst 2960 switches.
*Four departmental VLANs.
*Five IPv4 subnets.
*A point-to-point serial WAN connection.
*Static routing between the two locations.

**Technical Achievements**

1. **IPv4 Addressing and VLSM**
Designed five non-overlapping IPv4 subnets using VLSM, allocating address space according to departmental and WAN requirements.

2. **VLAN Segmentation**
Configured four departmental VLANs:
*VLAN 10: New York Sales
*VLAN 20: New York Engineering
*VLAN 30: Boston Sales
*VLAN 40: Boston Engineering
Each departmental switch was configured with a dedicated VLAN and a trunk allowing only the VLAN required for its connection.

3. **Inter-VLAN Routing**
Implemented IEEE 802.1Q router sub-interfaces to provide Layer 3 connectivity between departmental networks at each location.

4. **WAN Connectivity**
Established a point-to-point serial WAN connection between New York and Boston using the 200.15.10.96/30 subnet.

5. **Static Routing**
Configured static routes on both routers to enable communication between the departmental networks at different locations.

6. **Network Troubleshooting**
Investigated and resolved configuration issues involving:
*Incorrect router sub-interface assignments.
*Incorrect WAN IPv4 addressing.
*Failed ICMP connectivity.

Troubleshooting involved examining interface status, routing tables and packet behaviour using Cisco Packet Tracer Simulation Mode.

7. **Connectivity Verification**
Successfully verified:
*Departmental gateway connectivity.
*Inter-VLAN communication.
*Router-to-router WAN connectivity.
*End-to-end communication between New York and Boston.

**Lessons Learned**
The project reinforced several important networking principles:
*Accurate subnetting is essential for successful IP network design.
*Physical interface connections must match their logical configurations.
*An interface reporting up/up does not guarantee correct Layer 3 connectivity.
*Static routes must reference the correct destination networks and next-hop addresses.
*Restricting trunk ports to required VLANs improves traffic control and simplifies network administration.
*Structured troubleshooting is more effective than making configuration changes without identifying the root cause.
*Technical documentation and version control are important parts of maintaining a reproducible networking project.

**Future Development**
A future implementation is planned using GNS3 and OSPF dynamic routing.
The objective is to recreate the topology, establish OSPF neighbour relationships and compare dynamic routing with the static routing approach used in this implementation.

Additional security enhancements may include:
*Access Control Lists (ACLs).
*BPDU Guard on appropriate edge ports.
*Port security.
*Administratively disabling unused switch ports.

These enhancements are proposed for future laboratory work and were not part of the completed implementation.

**Conclusion**
This project demonstrates practical experience in network design, IPv4 addressing, VLAN configuration, inter-VLAN routing, WAN connectivity, static routing and network troubleshooting.
It also documents the process of developing a working network from an initial subnetting exercise and maintaining the resulting project using Git and GitHub.