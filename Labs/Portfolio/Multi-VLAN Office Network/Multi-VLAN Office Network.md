---
title: Multi-VLAN Office Network
description: A two-tier office network with six VLANs, HSRP gateway redundancy, OSPF, a Windows DHCP server, and access-layer security.
tags:
  - switching
  - routing
  - vlans
  - dhcp
  - security
  - stp
type: lab
category: portfolio
date: 2026-12-01
---
## Overview
Designed and configured a two-tier (collapsed core) office network with separation of traffic, redundancy, and security in mind. The network is segmented into six isolated groups: Engineering, Sales, Guests, Servers, Management, and IT. Redundancy is incorporated at the distribution layer and the default gateway to prevent loss of communication between devices in the event of something going wrong, like a hardware failure. The access layer is protected with essential security measures like port security, DHCP snooping, and Dynamic ARP Inspection to prevent unauthorized users/devices from gaining access into the network.
## Lab Architecture
![[Labs/Portfolio/Multi-VLAN Office Network/images/topology.png]]
**Overall Design**
* The network uses a two-tier network architecture with two distribution switches (`DSW1`, `DSW2`) that act as the core layer and the default gateway for the different VLANs in the network.  
* At the access layer, two switches (`ASW1`, `ASW2`) provide network connectivity to endpoint devices. 
* Devices are assigned to different VLANs: Engineering, Sales, Guests, Servers, Management, and IT. 
* For reaching outside the office network, an edge router (`R1`) provides connectivity to a simulated `ISP` router.

**Layer 2 Redundancy & Traffic Load Balancing**
* Layer 2 redundancy is implemented in the form of redundant links between the distribution and access layer switches. 
* `DSW1` and `DSW2` form a LACP EtherChannel (`Po1`) with two links to provide a redundant connection between them and increased shared bandwidth. 
* Rapid PVST+ prevents the formation of loops in the redundant LAN (Local Area Network) design and helps load-balance traffic from the different VLANs between the two distribution switches. 
* `DSW1` is the root bridge for VLANs 10 (Engineering), 20 (Sales), and 99 (Management). `DSW2` is the root bridge for VLANs 30 (Guests), 40 (Servers), and 50 (IT). 
* PortFast and BPDU Guard on access ports, and Root Guard on the distribution ports facing the access layer protect the spanning-tree topology from rogue switches.

**Layer 3 & First Hop Redundancy**
* The distribution switches (`DSW1`, `DSW2`) are configured with an SVI (Switch Virtual Interface) in each VLAN to perform inter-VLAN routing. 
* HSRP (Host Standby Redundancy Protocol) provides redundancy by giving each VLAN a shared virtual gateway address in `DSW1` and `DSW2`. 
* The active distribution switch for the current VLAN matches the spanning-tree root for that given VLAN to ensure traffic takes the shortest path. 
* Preempt and uplink tracking make the standby switch take over automatically if the active switch or its link to R1 fails.

**Services**
* A Windows server (WINSRV) is the DHCP server for the user VLANs. Both distribution switches relay DHCP to it.

**Security**
* Port security, DHCP snooping, and Dynamic ARP inspection protect the access layer.
* A guest ACL on the VLAN 30 SVI lets guests reach DHCP and the internet, but blocks every internal VLAN.
* A management ACL on the VLAN 99 SVI allows only the IT VLAN.
* SSH-only access is restricted by a VTY ACL.
* Unused ports are shutdown and parked in an unused VLAN.

**Management**
* SSH version 2 only, with local users, from the IT VLAN.

**Network Devices**

| Device | Role                                                                                                                                  |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| ISP    | Simulated internet provider, test loopback 192.0.2.1/32 (no routes to internal network)                                               |
| R1     | Edge router: routed links to both distribution switches, OSPF, PAT to the ISP, default route,  NTP source (Loopback0 10.255.255.1/32) |
| DSW1   | Distribution switch: spanning-tree root and HSRP active for VLANs 10, 20, 99, gateway SVIs, DHCP relay, ACLS                          |
| DSW2   | Distribution switch: spanning-tree root and HSRP active for VLANs 30, 40, 50, gateway SVIs, DHCP relay, ACLs                          |
| ASW1   | Access switch for Engineering and Sales                                                                                               |
| ASW2   | Access switch for Guests, Servers, and Management                                                                                     |
**Network Links**

| Link | From            | To              | Type                                    |
| ---- | --------------- | --------------- | --------------------------------------- |
| 1    | R1 e0/0         | DSW1 e0/0       | Routed, 10.255.0.0/30 (R1 .1, DSW1 .2)  |
| 2    | R1 e0/1         | DSW2 e0/0       | Routed, 10.255.0.4/30 (R1 .5, DSW2 .6)  |
| 3    | R1 e0/2         | ISP e0/0        | Routed, 198.51.100.0/30 (R1 .2, ISP .1) |
| 4,5  | DSW1 e0/1, e0/2 | DSW2 e0/1, e0/2 | LACP EtherChannel (Po1), trunk          |
| 6    | DSW1 e0/3       | ASW1 e0/0       | Trunk                                   |
| 7    | DSW2 e0/3       | ASW1 e0/1       | Trunk                                   |
| 8    | DSW1 e1/0       | ASW2 e0/0       | Trunk                                   |
| 9    | DSW2 e1/0       | ASW2 e0/1       | Trunk                                   |
**Client Devices**

| Endpoint                                                                                                | Port      | VLAN |
| ------------------------------------------------------------------------------------------------------- | --------- | ---- |
| PC-ENG-00 (Alpine Linux)                                                                                | ASW1 e0/2 | 10   |
| PC-ENG-01 (VPC)                                                                                         | ASW1 e0/3 | 10   |
| ROGUE (Alpine Linux container running dnsmasq as a fake DHCP server, shut down until the security test) | ASW1 e1/2 | 10   |
| PC-SALES-00 (Alpine Linux)                                                                              | ASW1 e1/0 | 20   |
| PC-SALES-01 (VPC)                                                                                       | ASW1 e1/1 | 20   |
| PC-GUEST-00 (VPC)                                                                                       | ASW2 e0/2 | 30   |
| PC-GUEST-01 (VPC)                                                                                       | ASW2 e0/3 | 30   |
| SRV (Alpine Linux)                                                                                      | ASW2 e1/0 | 40   |
| SRV-WIN (Windows Server 2019 VM in GNS3 as a DHCP server)                                               | ASW2 e1/1 | 40   |
| PC-ADMIN (Alpine Linux)                                                                                 | ASW2 e1/2 | 50   |
## Tools & Technologies
GNS3 · Cisco IOS · VLANs · Rapid PVST+ · EtherChannel · STP · Port Security · DHCP Snooping · DAI · SSH · FHRP · SVIs
## What I Implemented
- [[#Step 1 – Base Configuration|Base Configuration]]: Configured network devices with a hostname, domain name, login banner, assigned interface descriptions, and disabled unused ports.
- [[#Step 2 – VLSM Addressing Plan|VLSM Addressing Plan]]:  Subnetted the given address block with VLSM and document every VLAN, gateway, and range.
- [[#Step 3 – VLANs, Trunks, Native VLAN & Routed Ports|VLANs, Trunks, Native VLAN & Routed Ports]]:  Configured access ports, 802.1Q trunks, a custom native VLAN, parked unused ports, configured allowed VLANs on trunks, and disabled DTP.
- [[#Step 4 – EtherChannel (LACP)|EtherChannel (LACP)]]:  Bundled the distribution uplinks into a LACP EtherChannel.
- [[#Step 5 – Spanning Tree|Spanning Tree (PVST+)]]:  Configured Rapid PVST+ with a different root bridge per VLAN to load-balance traffic between both distribution switches.
- [[#Step 6 – Inter-VLAN Routing|Inter-VLAN Routing]]:  Created SVIs on both distribution switches so devices in different VLANs can communicate.
- [[#Step 7 - Routing|Routing]]: Configured OSPF so the distribution switches and R1 share routes automatically.
- [[#Step 8 - First Hop Redundancy|First Hop Redundancy]]: Configured both distribution switches as the default gateways with only one being active at a time. In the event of a failure, the other switch takes over.
- [[#Step 9 - Edge and Internet Access|Edge and Internet Access]]: Configured the connection between the edge router and a simulated ISP, which clients can use to simulate outside the network communication.
- [[#Step 10 - Static & Dynamic IP Assignment|Static & Dynamic IP Assignment]]: A dedicated DHCP server running on Windows server assigns IPs automatically to clients in the network.
- [[#Step 11 - Security|Security]]: Access switches are configured with port security, DHCP snooping, and Dynamic ARP Inspection to limit unauthorized access and prevent attacks like DHCP and ARP poisoning.
- [[#Step 12 - ACL|ACL]]: Restricted access to certain parts of the network by implementing Access Control Lists (ACLs) at the distribution layer.
- [[#Step 13 - Management|Management]]: Locked down access to the management VLAN to authorize only SSH connections from the IT VLAN.
- [[#Step 14 - NTP|NTP]]: Configured all network devices to synchronize their time.
## Implementation
> [!tip] How to read the configs
> Each step names the device it was configured on, and the prompt in every code block shows the device and the mode. When the same configuration applies to several devices, one device is shown in full. The others follow the same pattern: take their interface numbers from the **Network links** and **Client devices** tables, and their VLANs and addresses from the **VLSM addressing plan**.
### Step 1 – Base Configuration
**Configured on**: DSW1, DSW2, ASW1, ASW2, R1, ISP  · Shown: DSW1

Every network device is configured with the same baseline configuration: hostname, domain, legal login banner, used ports are assigned a description, and all unused ports are shutdown.

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname DSW1
DSW1(config)# ip domain-name withabran.com
DSW1(config)# banner motd # Authorized access only #

DSW1(config)#interface e0/0
DSW1(config-if)#description R1-E0/0
DSW1(config-if)#interface e0/1
DSW1(config-if)#description DSW2-E0/1
DSW1(config-if)#interface e0/2
DSW1(config-if)#description DSW2-E0/2
DSW1(config-if)#interface e0/3
DSW1(config-if)#description ASW1-E0/0
DSW1(config-if)#interface e1/0
DSW1(config-if)#description ASW2-E0/0
DSW1(config-if)#interface range e1/1-3,e2/0-3,e3/0-3
DSW1(config-if-range)#shutdown
```

**Other devices**: DSW2, ASW1, ASW2, and ISP apply the same configuration with the same commands.
* Each device is assigned their own unique hostname.
* Each interface description names the neighbor at the other end of the link from the **Network Links** table. For example, ASW1's e0/0 port is assigned `R1-E0/0`.
* On the access switches, ports facing endpoints are described after the client from the **Client Devices** table. For example, ASW1's e0/2 port is assigned `PC-ENG-00`.
* ASW1's e1/2 port is not given a description and remains active on purpose to carry out a rogue attack during the security section of the lab.

**Why**: 
* The **hostname** shows up in the console prompt, logs, CDP, and helps determine which device you're on.
* **Interface descriptions** name the device and port at the other end of each link, which can help when troubleshooting.
* **Domain name** is needed to generate the RSA keys needed for SSH in the management section of this lab.
* The **banner** warns that access is restricted.
* **Shutting down unused ports** means nobody can plug into a spare port to gain access to the network.
### Step 2 – VLSM Addressing Plan
The `192.168.10.0/23` IP address was used to create the subnets for all the groups with their required host count from largest to smallest. Every subnet needs room for its hosts, SVIs at DSW1 and DSW2, and the shared virtual default gateway.

| VLAN | Name                   | Hosts needed | Subnet            | Usable range          | Gateway (HSRP virtual IP) |
| ---- | ---------------------- | ------------ | ----------------- | --------------------- | ------------------------- |
| 10   | ENGINEERING            | 100          | 192.168.10.0/25   | 192.168.10.1 - .126   | 192.168.10.1              |
| 30   | GUEST                  | 50           | 192.168.10.128/26 | 192.168.10.129 - .190 | 192.168.10.129            |
| 20   | SALES                  | 40           | 192.168.10.192/26 | 192.168.10.193 - .254 | 192.168.10.193            |
| 40   | SERVERS                | 20           | 192.168.11.0/27   | 192.168.11.1 - .30    | 192.168.11.1              |
| 99   | MGMT                   | 12           | 192.168.11.32/28  | 192.168.11.33 - .46   | 192.168.11.33             |
| 50   | IT                     | 2            | 192.168.11.48/29  | 192.168.11.49 - .54   | 192.168.11.49             |
| 998  | PARKING (unused ports) | N/A          | N/A               | N/A                   | N/A                       |
| 999  | NATIVE (unused)        | N/A          | N/A               | N/A                   | N/A                       |
Given the current network requirements, the IP range from `192.168.11.56` to `192.168.11.255` is available for growth.

**Subnet Wildcard Masks**
The wildcard masks were calculated using the subnet table above. They will be used during the ACL creation process to restrict communication between the different groups in the network.

| VLAN | Subnet            | Wildcard Mask |
| ---- | ----------------- | ------------- |
| 10   | 192.168.10.0/25   | 0.0.0.127     |
| 20   | 192.168.10.192/26 | 0.0.0.63      |
| 30   | 192.168.10.128/26 | 0.0.0.63      |
| 40   | 192.168.11.0/27   | 0.0.0.31      |
| 50   | 192.168.11.48/29  | 0.0.0.7       |
| 99   | 192.168.11.32/28  | 0.0.0.15      |
Wildcard masks behave opposite to subnet masks. In a subnet mask, all 1 bits must match and the opposite is true for wildcard masks where all 0 bits must match. A quick way to calculate the wildcard mask is to simply subtract the network address from the broadcast address. For example, for `192.168.10.0/25` the wildcard mask is `0.0.0.127` because 127 - 0 is equal to 127. The wildcard mask indicates that the first 3 octets must match exactly and on the last octet, only the first bit must match. The 127 is the largest value of the last 7 remaining bits that can be any value.

**Management Static Addresses**
Static IPs are assigned to switches and routers to reach them for management purposes.
Switches are assigned an IP in the management VLAN (99) and routers in a loopback interface.

| Device | VLAN/Interface | Address       | Gateway (HSRP Virtual IP) |
| ------ | -------------- | ------------- | ------------------------- |
| DSW1   | 99             | 192.168.11.34 | 192.168.11.33             |
| DSW2   | 99             | 192.168.11.35 | 192.168.11.33             |
| ASW1   | 99             | 192.168.11.36 | 192.168.11.33             |
| ASW2   | 99             | 192.168.11.37 | 192.168.11.33             |
| ISP    | Loopback 0     | 192.0.2.1     | N/A                       |
| R1     | Loopback 0     | 10.255.255.1  | N/A                       |

**Devices Static Addresses**
Servers and the administrator computer are assigned a static IP address.

| Device   | VLAN | Address       | Gateway (HSRP Virtual IP) |
| -------- | ---- | ------------- | ------------------------- |
| PC-ADMIN | 50   | 192.168.11.52 | 192.168.11.49             |
| SRV      | 40   | 192.168.11.10 | 192.168.11.1              |
| SRV-WIN  | 40   | 192.168.11.11 | 192.168.11.1              |

**SVI Static Addresses**
DSW1 and DSW2 are responsible for performing inter-VLAN routing, therefore they must have a SVI (Switch Virtual Interface) for the VLANs they should route traffic for. Each SVI is assigned a static IP.

| Device | VLAN 10      | VLAN 20        | VLAN 30        | VLAN 40      | VLAN 50       | VLAN 99       |
| ------ | ------------ | -------------- | -------------- | ------------ | ------------- | ------------- |
| DSW1   | 192.168.10.2 | 192.168.10.194 | 192.168.10.130 | 192.168.11.2 | 192.168.11.50 | 192.168.11.34 |
| DSW2   | 192.168.10.3 | 192.168.10.195 | 192.168.10.131 | 192.168.11.3 | 192.168.11.51 | 192.168.11.35 |

**Router & Switch Interface Static Addresses**
Router interfaces and routed ports on the distribution switches are assigned static IP addresses.

| Device | Interface | IP           |
| ------ | --------- | ------------ |
| R1     | e0/0      | 10.255.0.1   |
| R1     | e0/1      | 10.255.0.5   |
| R1     | e0/2      | 198.51.100.2 |
| ISP    | e0/0      | 198.51.100.1 |
| DSW1   | e0/0      | 10.255.0.2   |
| DSW2   | e0/0      | 10.255.0.6   |

### Step 3 – VLANs, Trunks, Native VLAN & Routed Ports
**Configured on**: DSW1, DSW2, ASW1, ASW2  · Shown: DSW1 (VLANS and trunks), ASW1 (access ports)

**VLANs** 
All switches are configured with the same VLANs so traffic can reach its destination by traveling through any of the switches.

```text
DSW1> enable
DSW1#configure terminal
DSW1(config)#vtp mode transparent

DSW1(config)#vlan 10
DSW1(config-vlan)#name ENGINEERING
DSW1(config-vlan)#vlan 20
DSW1(config-vlan)#name SALES
DSW1(config-vlan)#vlan 30
DSW1(config-vlan)#name GUEST
DSW1(config-vlan)#vlan 40
DSW1(config-vlan)#name SERVERS
DSW1(config-vlan)#vlan 50
DSW1(config-vlan)#name IT
DSW1(config-vlan)#vlan 99
DSW1(config-vlan)#name MGMT
DSW1(config-vlan)#vlan 998
DSW1(config-vlan)#name PARKING
DSW1(config-vlan)#vlan 999
DSW1(config-vlan)#name NATIVE
```

**Why**:  VTP is set to transparent to stop switches from learning or overwriting VLANs from each other.

**Trunk Ports** 
All links between switches are configured as trunks to carry traffic from multiple VLANs. On DSW1, the two links to DSW2 (`e0/1-2`) and the links to both access switches (`e0/1`, `e1/0`) are configured as trunks ports.

```text
DSW1> enable
DSW1# configure terminal
DSW1(config)# interface range e0/1-3, e1/0
DSW1(config-if-range)# switchport trunk encapsulation dot1q
DSW1(config-if-range)# switchport mode trunk
DSW1(config-if-range)# switchport trunk native vlan 999
DSW1(config-if-range)# switchport nonegotiate
DSW1(config-if-range)# switchport trunk allowed vlan 10,20,30,40,50,99
```

Other switches use the same trunk commands on each of their trunk ports from the **Network Links** table. 
* DSW2 (`e0/1-2`, `e0/3`, `e1/0`), ASW1 (`e0/0-1`), and ASW2 (`e0/0-1`).

**Why**:
* Network traffic travels untagged in the **native VLAN**, therefore it is important to match it on all switches to prevent native VLAN mismatch errors.
* Ports are configured to a static port type using the **`nonegotiate`** command so no port can negotiate itself into trunking. It must be configured after **`switchport mode trunk`**.
* The native VLAN is left off the **allowed list**, so nothing crosses the trunk untagged.

**Access Ports**
Switch ports that connect to client devices are locked to a single VLAN.

```text
ASW1> enable
ASW1# configure terminal
ASW1(config)# interface range e0/2-3, e1/2
ASW1(config-if-range)# switchport mode access
ASW1(config-if-range)# switchport access vlan 10
ASW1(config-if-range)# switchport nonegotiate
ASW1(config-if-range)# interface range e1/0-1
ASW1(config-if)# switchport mode access
ASW1(config-if)# switchport access vlan 20
ASW1(config-if)# switchport nonegotiate
```

**Other devices** :  ASW2 applies the same commands, with the ports and VLANs from the **Client Devices** table.
* `e0/2-3` VLAN 30, `e1/0-1` VLAN 40, and `e1/2 VLAN 50.

**Unused ports**
All unused ports are moved into a parking VLAN and kept shutdown.

```text
ASW1> enable
ASW1# configure terminal
ASW1(config)# interface range e1/1-3, e2/0-3, e3/0-3
ASW1(config-if-range)# switchport mode access
ASW1(config-if-range)# switchport access vlan 998
```

**Other devices**: All other switches use the same commands to park each of their unused ports.

**Why**:
* **Parking unused ports** in VLAN 998, which isn't allowed on any trunk, means a spare port enabled by mistake still can't reach anything.

**Routed Ports**
Ports on DSW1 and DSW2 that connect to R1 must be configured as routed because they will be assigned an IP.

```
DSW1(config)#interface e0/0
DSW1(config-if)#no switchport
```

**Other devices**: DSW2 performs the same command on its e0/0 port that connects to R1.
### Step 4 – EtherChannel (LACP)
**Configured on**: DSW1, DSW2  · Shown: DSW1

The redundant links between DSW1 and DSW2 (e0/1-2) are grouped into one logical link.

```text
DSW1> enable
DSW1# configure terminal
DSW1(config)# interface range e0/1-2
DSW1(config-if-range)# channel-group 1 mode active
DSW1(config-if-range)# exit
DSW1(config)# interface port-channel 1
DSW1(config-if)# switchport trunk encapsulation dot1q
DSW1(config-if)# switchport mode trunk
DSW1(config-if)# switchport trunk native vlan 999
DSW1(config-if)# switchport nonegotiate
DSW1(config-if)# switchport trunk allowed vlan 10,20,30,40,50,99
```

**Other devices**: DSW2 performs the same exact configuration to create its own logical link.

**Why**:
* A logical link must be created to group the redundant links between DSW1 and DSW2 to prevent STP from blocking all, but one in its attempt to prevent loops.
### Step 5 – Spanning Tree
**Theory**: [[The Need for Spanning Tree]] · [[Classical Spanning Tree]]

**Configured on**: DSW1, DSW2, ASW1, ASW2  · Shown: DSW1, DSW2

Spanning Tree is configured on all switches to prevent loops as a result of the redundant links between them. DSW1 and DSW2 are configured as the primary and secondary root bridges for a set amount of VLANs to distribute load among both and prevent wasted bandwidth.

```text
DSW1> enable
DSW1# configure terminal
DSW1(config)# spanning-tree mode rapid-pvst
DSW1(config)# spanning-tree vlan 10,20,99 root primary
DSW1(config)# spanning-tree vlan 30,40,50 root secondary
DSW1(config)# end
```

DSW1 is configured as the root bridge for VLANs 10, 20, and 99 and the secondary root bridge for VLANs 30, 40, and 50.

```text
DSW2> enable
DSW2# configure terminal
DSW2(config)# spanning-tree mode rapid-pvst
DSW2(config)# spanning-tree vlan 30,40,50 root primary
DSW2(config)# spanning-tree vlan 10,20,99 root secondary
```

DSW2 is configured as the primary root bridge for VLANS 30, 40, and 50 and the secondary root bridge for VLANS 10, 20, and 99.

**Other devices**: ASW1 and ASW2 only enable RSTP+ because they should never become root bridges.

**Why**: With a single root, each access switch blocks one uplink for every VLAN, so half the bandwidth sits idle. Splitting roots means each uplink forwards for some VLANs and stays as the backup for the others. Each distribution switch is also the secondary root for the other’s VLANs, so if one fails the other takes over.
### Step 6 – Inter-VLAN Routing
**Configured on**: DSW1, DSW2  · Shown: DSW1

DSW1 and DSW2 are layer 3 switches responsible for performing inter-VLAN routing. Each switch is configured with a SVI (Switch Virtual Interface)  for each of the VLANs it should be able route traffic for.

```text
DSW1> enable
DSW1(config)#ip routing

DSW1(config)#interface vlan 10
DSW1(config-if)#ip address 192.168.10.2 255.255.255.128
DSW1(config-if)#no shutdown

DSW1(config-if)#interface vlan 20
DSW1(config-if)#ip address 192.168.10.194 255.255.255.192
DSW1(config-if)#no shutdown

DSW1(config)#interface vlan 30
DSW1(config-if)#ip address 192.168.10.130 255.255.255.192
DSW1(config-if)#no shutdown

DSW1(config)#interface vlan 40
DSW1(config-if)#ip address 192.168.11.2 255.255.255.224
DSW1(config-if)#no shutdown

DSW1(config)#interface vlan 50
DSW1(config-if)#ip address 192.168.11.50 255.255.255.248
DSW1(config-if)#no shutdown

DSW1(config)#interface vlan 99
DSW1(config-if)#ip address 192.168.11.34 255.255.255.240
DSW1(config-if)#no shutdown

DSW1(config)#interface e0/0
DSW1(config-if)#no switchport
DSW1(config-if)#ip address 10.255.0.2 255.255.255.252
```

**Other devices**: DSW2 is configured with the same SVIs, but each with a different IP. The IPs used for DSW2 are shown in the **DSW1 and DSW2 SVI Static Addresses** table.

**Why**:
* DSW1 and DSW2 are layer 3 switches so clients  use them as their default gateway instead of R1.
* Router on a stick is avoided to perform inter-VLAN routing, which can cause bottlenecks.
* DSW1 and DSW2 configure their link to R1 as a routed port and assign it an IP. This link serves as their default gateway for traffic destined outside the network.
### Step 7 - Routing
**Configured on**: DSW1, DSW2, R1  · Shown: DSW1, R1

Both distribution switches and R1 are configured to automatically share routing information between them using OSPF (Shortest Path First).

```text
DSW1(config)#router ospf 1
DSW1(config-router)#router-id 1.1.1.1
DSW1(config-router)#network 10.255.0.0 0.0.0.3 area 0
DSW1(config-router)#network 192.168.10.0 0.0.1.255 area 0
DSW1(config-router)#passive-interface default
DSW1(config-router)#no passive-interface e0/0
```

DSW1 activates OSPF on its e0/0 routed port towards R1 and its SVIs so it can learn routes from R1 and share its SVI routes with R1.

**Other devices**: DSW2 uses the same configuration as DSW1 following the **Network Links** table to ensure the right interfaces are activated and can start sharing and learning routing information.

```text
R1(config)#interface e0/0
R1(config-if)#ip address 10.255.0.1 255.255.255.252
R1(config-if)#no shutdown
R1(config-if)#interface e0/1
R1(config-if)#ip address 10.255.0.5 255.255.255.252
R1(config-if)#no shutdown

R1(config)#router ospf 1
R1(config-router)#router-id 3.3.3.3
R1(config-router)#network 10.255.0.0 0.0.0.7 area 0
R1(config-router)#default-information originate
```

R1 assigns IPs to its ports connected to DSW1 and DSW2.  These ports are also activated with OSPF using wildcards so R1 can share its routes and learn new ones.

**Why**:
* Both distribution switches and R1 use OSPF to automatically share routing information between each other without the need to manually configure static routes.
* Wildcard masks are used to activate OSPF in the ports through which routes are supposed to be learned and shared.
* Both distribution switches only share their known routes with R1 by setting all their interfaces as passive except the one that connects to R1.
### Step 8 - First Hop Redundancy
**Configured on**: DSW1, DSW2  · Shown: DSW1

DSW1 and DSW2 share a virtual IP per VLAN that clients can use as their default gateway. In the event of a switch failure, clients can still reach their default gateway by communicating with the other switch.

```text
DSW1(config)#track 1 interface Ethernet 0/0 line-protocol

DSW1(config)#interface vlan 10
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 10 ip 192.168.10.1
DSW1(config-if)#standby 10 priority 110
DSW1(config-if)#standby 10 preempt
DSW1(config-if)#standby 10 track 1 decrement 20

DSW1(config)#interface vlan 20
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 20 ip 192.168.10.193
DSW1(config-if)#standby 20 priority 110
DSW1(config-if)#standby 20 preempt
DSW1(config-if)#standby 20 track 1 decrement 20

DSW1(config)#interface vlan 30
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 30 ip 192.168.10.129
DSW1(config-if)#standby 30 preempt
DSW1(config-if)#standby 30 track 1 decrement 20

DSW1(config)#interface vlan 40
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 40 ip 192.168.11.1
DSW1(config-if)#standby 40 preempt
DSW1(config-if)#standby 40 track 1 decrement 20

DSW1(config)#interface vlan 50
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 50 ip 192.168.11.49
DSW1(config-if)#standby 50 preempt
DSW1(config-if)#standby 50 track 1 decrement 20

DSW1(config)#interface vlan 99
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 99 ip 192.168.11.33
DSW1(config-if)#standby 99 priority 110
DSW1(config-if)#standby 99 preempt
DSW1(config-if)#standby 99 track 1 decrement 20
```

DSW1 is configured as the primary default gateway for VLANs 10, 20, and 99. These are the same VLANs for which DSW1 is the root bridge in the spanning-tree topology. It is important to match these settings to prevent traffic taking unnecessary routes.

**Other devices**: DSW2 uses the same commands to assign a virtual IP to its SVIs. It functions as the primary default gateway for VLANs 30, 40, and 50.

**Why**:
* **Preempt**: A switch with a higher priority takes the role back after it recovers.
* **Tracking**: When a switch's link to R1 (`e0/0`) goes down, its priority drops by 20, which makes the other switch the higher one and moves the into active role.
* **HSRP v2**: Version 2 has to be set on every SVI that uses it and the same on both switches.
### Step 9 - Edge and Internet Access
**Configured on**: R1, ISP  · Shown: R1, ISP

The link between the edge router (R1) and the ISP is configured to simulate user traffic traveling outside the office's network to an ISP. It simply proves users are able to travel out to the internet and back.

```text
R1(config)#interface e0/2
R1(config-if)#ip address 198.51.100.2 255.255.255.252
R1(config-if)#no shutdown
R1(config)#ip route 0.0.0.0 0.0.0.0 ethernet 0/2 198.51.100.1

ISP(config)#interface e0/0
ISP(config-if)#ip address 198.51.100.1 255.255.255.252
ISP(config-if)#no shutdown

ISP(config)#interface loopback 0
ISP(config-if)#ip address 192.0.2.1 255.255.255.255
```

The link between R1 and ISP is configured so traffic can travel out to the simulated ISP.  When R1 receives traffic for which it does not have a route, it sends it out to the ISP.

```text
R1(config-if)#interface range e0/0-1
R1(config-if)#ip nat inside
R1(config)#interface e0/2
R1(config-if)#ip nat outside

R1(config)#ip access-list standard NAT-INSIDE
R1(config-std-nacl)#permit 192.168.10.0 0.0.1.255
R1(config)ip nat inside source list NAT-INSIDE interface e0/2 overload
```

The office network uses private addresses, which cannot be used to travel out to the internet. Therefore, network address translation (PAT) is used so requests traveling out to the ISP use the public IP configured on R1's e0/2 port.
### Step 10 - Static & Dynamic IP Assignment
**Configured on**: DSW1, DSW2, SRV-WIN, Engineering clients, Sales Clients, Guest clients  · Shown: DSW1, SRV-WIN, PC-ENG-00, PC-SALES-00, PC-GUEST-00

Network connected devices can be configured manually with a static IP or be configured to receive an IP dynamically through DHCP.

![[winsrv-ip-assignment.png]]

SRV-WIN is configured with a permanent IP that will not change automatically.

**Other devices**: SRV, PC-ADMIN are also configured with a static IP by going through their respective network configuration options.

**DHCP Server Configuration**
SRV-WIN is configured as the Dynamic Host Configuration Protocol (DHCP) server.

![[dhcp-scopes.png]]

The DHCP server is responsible for assigning IPs to devices in the Engineering, sales, and Guests departments. The appropriate IP reservations were made to avoid assigning IPs reserved for specific purposes like SVIs and default gateways.

```text
PC-ENG-00:~# ip route
default via 192.168.10.1 dev eth0 metric 1702
192.168.10.0/25 dev eth0 proto kernel scope link src 192.168.10.4

PC-SALES-00:~# ip route
default via 192.168.10.193 dev eth0 metric 1838
192.168.10.192/26 dev eth0 proto kernel scope link src 192.168.10.196

PC-GUEST-00> ip dhcp
DORA IP 192.168.10.132/26 GW 192.168.10.129

```

Devices in the Engineering, Sales, and Guest VLANs receive an IP automatically.

**DHCP Relay Configuration**

```text
DSW1(config)#interface vlan 10
DSW1(config-if)#ip helper-address 192.168.11.11
DSW1(config)#interface vlan 20
DSW1(config-if)#ip helper-address 192.168.11.11
DSW1(config)#interface vlan 30
DSW1(config-if)#ip helper-address 192.168.11.11
```

DSW1 and DSW2 function as DHCP relay agents that forward requests towards the DHCP server located in SRV-WIN. 

**Other devices**: DWS2 is configured with the same settings.

**Why**:
* `ip helper-address` is needed because clients use broadcast messages to find and acquire an IP from a DHCP server. However, broadcast messages cannot travel between VLANs, which is needed in this case because SRV-WIN is located in a separate VLAN.
### Step 11 - Security
**Configured on**: ASW1, ASW2, ROGUE  · Shown: ASW1, ROGUE

Secured access switches with port security, DHCP snooping, and Dynamic ARP inspection to prevent attacks like DHCP and ARP poisoning. A DHCP poisoning attack is carried out before and after the implementation of these security measures to test their effectiveness.

**Rogue Client IP Configuration**
The rogue client assigns itself a static IP and default gateway.

```
ROGUE:~# ip route
default via 192.168.10.1 dev eth0
192.168.10.0/25 dev eth0 proto kernel scope link src 192.168.10.126
```

- A client that accepts the offer sends its traffic to the rogue first. With IP forwarding enabled, the rogue can inspect the traffic and pass it on to the legitimate gateway, so the client doesn't notice.

**Rogue attack simulation**
Create `/etc/dnsmasq-rogue.conf` with the following content:

```text
port=0
interface=eth0
bind-interfaces
dhcp-range=192.168.10.100,192.168.10.110,255.255.255.128,12h
dhcp-option=option:router,192.168.10.126
dhcp-option=option:dns-server,192.168.10.126
dhcp-authoritative
log-dhcp
```

The ROGUE node configures a DHCP server in the range of `192.168.10.100` to `192.168.10.110` and offers its own IP (`192.168.10.126`) as the default gateway to other clients. A client that accepts the offer sends its traffic to the rogue client first, the traffic is inspected, and then forwarded to the legitimate default gateway. The client never notices that this is taking place.

```text
dnsmasq --conf-file=/etc/dnsmasq-rogue.conf --no-daemon
```

```text
dnsmasq-dhcp: 26875003 client provides name: PC-ENG-01
dnsmasq-dhcp: 26875003 DHCPREQUEST(eth0) 192.168.10.107 00:50:79:66:68:02
dnsmasq-dhcp: 26875003 tags: eth0
dnsmasq-dhcp: 26875003 DHCPACK(eth0) 192.168.10.107 00:50:79:66:68:02 PC-ENG-01
dnsmasq-dhcp: 26875003 requested options: 1:netmask, 3:router, 6:dns-server, 15:domain-name
```

The DHCP server executes in the background and eventually receives a request from PC-ENG-01.

```text
PC-ENG-01> show ip

NAME        : PC-ENG-01[1]
IP/MASK     : 192.168.10.107/25
GATEWAY     : 192.168.10.126
DNS         : 192.168.10.126
DHCP SERVER : 192.168.10.126
DHCP LEASE  : 43060, 43200/21600/37800
MAC         : 00:50:79:66:68:02
LPORT       : 20000
RHOST:PORT  : 127.0.0.1:30000
MTU         : 1500
```

PC-ENG received an IP in the range of the DHCP server configured by the ROGUE node.

**Port Security**
Implemented port security at the access layer to limit the number of mac addresses an access port is able to learn. PortFast was also implemented to rapidly transition access ports to forwarding without the need to go through the spanning-tree states.

```text
ASW1# configure terminal
ASW1(config)# interface range e0/2-3, e1/0-2
ASW1(config-if-range)# spanning-tree portfast
ASW1(config-if-range)# spanning-tree bpduguard enable
ASW1(config-if-range)# switchport port-security
ASW1(config-if-range)# switchport port-security maximum 2
ASW1(config-if-range)# switchport port-security mac-address sticky
ASW1(config-if-range)# switchport port-security violation restrict
```

**Other devices**: ASW2 uses the same commands on its ports connected to end devices (e0/2-3, e1/0-2).

**DHCP Snooping & ARP Inspection**
Configured ARP inspection and DHCP snooping at the access layer to configure trusted and untrusted interfaces, which influences what ASW1 and DSW2 do with ARP and DHCP messages that go through them.

```text
ASW1# configure terminal
ASW1(config)# ip dhcp snooping
ASW1(config)# ip dhcp snooping vlan 10,20,30
ASW1(config)# no ip dhcp snooping information option
ASW1(config)# ip arp inspection vlan 10,20,30
ASW1(config)# interface range e0/0-1
ASW1(config-if-range)# ip dhcp snooping trust
ASW1(config-if-range)# ip arp inspection trust
```

**Other devices**: ASW2 uses the same commands to configure its trusted ports (e0/0-1) towards the internal network.

**Why**:
* `no ip dhcp snooping information option` is needed because switches will drop messages that arrive through untrusted interfaces with this option set.
* ASW1 and ASW2 trust only the uplinks towards the network devices because we have control over those devices.

**Security verification**
PC-ENG received an IP from the legitimate DHCP server instead of the ROGUE node after the security measures were implemented.

```
PC-ENG-01> ip dhcp
DORA IP 192.168.10.4/25 GW 192.168.10.1
```
### Step 12 - ACL
**Configured on**: DSW1, DSW2  · Shown: DSW1
Access control lists (ACLs) are implemented to limit communication between subnets in the network.

**Guest VLAN ACL**
An inbound ACL is applied to SVI 30 to only allow clients in the GUEST VLAN to reach the DHCP server, the internet (ISP), and block all attempts of communication with other internal VLANs.

```text
DSW1(config)#ip access-list extended GUEST-IN
DSW1(config-ext-nacl)#10 permit udp any eq bootpc any eq bootps
DSW1(config-ext-nacl)#20 deny ip any 192.168.10.0 0.0.0.127
DSW1(config-ext-nacl)#30 deny ip any 192.168.10.192 0.0.0.63
DSW1(config-ext-nacl)#40 deny ip any 192.168.11.0 0.0.0.31
DSW1(config-ext-nacl)#50 deny ip any 192.168.11.48 0.0.0.7
DSW1(config-ext-nacl)#60 deny ip any 192.168.11.32 0.0.0.15
DSW1(config-ext-nacl)#65 deny ip any 10.255.0.0 0.0.255.255
DSW1(config-ext-nacl)#70 permit ip any any
DSW1(config-ext-nacl)#interface vlan 30
DSW1(config-if)#ip access-group GUEST-IN in
```

**Other devices**: DSW2 applies the same configuration on its SVI 30.

```text
PC-GUEST-00> ip dhcp
DORA IP 192.168.10.133/26 GW 192.168.10.129

PC-GUEST-00> ping 192.168.10.197
*192.168.10.131 icmp_seq=1 ttl=255 time=2.211 ms (ICMP type:3, code:13, Communication administratively prohibited)
```

PC-GUEST-00 can successfully receive an IP from the DHCP server, but attempts to communicate with clients in other VLANs are blocked.

**Management VLAN ACL**
ACLs are also implemented to restrict access to the management VLAN only to devices in the IT VLAN.

```text
DSW1(config)#ip access-list extended TO-MGMT
DSW1(config-ext-nacl)#10 permit ip 192.168.11.48 0.0.0.7 192.168.11.32 0.0.0.15
DSW1(config-ext-nacl)#20 deny ip any any log
DSW1(config-ext-nacl)#interface vlan 99
DSW1(config-if)#ip access-group TO-MGMT out
DSW1(config-if)#exit

DSW1(config)#ip access-list extended BLOCK-MGMT
DSW1(config-ext-nacl)#10 deny ip any 192.168.11.32 0.0.0.15
DSW1(config-ext-nacl)#20 permit ip any any
DSW1(config-ext-nacl)#interface vlan 10
DSW1(config-if)#ip access-group BLOCK-MGMT in
DSW1(config-if)#interface vlan 20
DSW1(config-if)#ip access-group BLOCK-MGMT in
DSW1(config-if)#interface vlan 40
DSW1(config-if)#ip access-group BLOCK-MGMT in
```

Two ACLs are used to ensure that only devices in the IT VLAN will reach the Management VLAN, which is used to make configuration changes to the network devices.

**Other devices**: ASW2 is configured with the same settings.

**Why**
* The `BLOCK-MGMT` is needed in addition to the `TO-MGMT` because without it clients in other VLANS can still reach the Management VLAN in DSW1 and DSW2.  This is because `TO-MGMT` is only applied when requests leave the distribution layer toward the access layer in VLAN 30.

A client in the Engineering VLAN is blocked when it tries to communicate with hosts in the Management VLAN. Only clients in the IT VLAN can successfully communicate with the Management VLAN.

```text
PC-ENG-01> ping 192.168.11.35

*192.168.10.2 icmp_seq=1 ttl=255 time=2.700 ms (ICMP type:3, code:13, Communication administratively prohibited)

PC-ADMIN:~# ping 192.168.11.35
PING 192.168.11.35 (192.168.11.35) 56(84) bytes of data.
64 bytes from 192.168.11.35: icmp_seq=1 ttl=255 time=2.68 ms
64 bytes from 192.168.11.35: icmp_seq=2 ttl=255 time=4.47 ms
```
### Step 13 - Management
**Configured on**: all network devices  · Shown: DSW1, R1

Configured network devices with an IP address in their management VLAN for remote communication. An access list is also added to each of them to restrict what devices are allowed to connect to them remotely and through which mechanism.

**Management IP**
R1 is configured with a loopback address that can be used to remotely access it.

```text
R1(config)#interface loopback 0
R1(config-if)#ip address 10.255.255.1 255.255.255.255
```

Switches are configured with an IP in the management VLAN (99) and a default gateway.

```text
DSW1(config)#interface vlan 99
DSW1(config-if)#ip address 192.168.11.34 255.255.255.240

DSW1(config)#ip default-gateway 192.168.11.33
```

It is important for ASW1 and ASW2 to disable routing with the `no ip routing` command in global configuration mode. Otherwise, the `default-gateway` command will be ignored and they will not reply back to requests.

**Why a default gateway**: the default gateway allows switches to send replies back to the device communicating with it remotely.

**Other devices**: DSW2, ASW1, ASW2 use the same commands to configure their respective management IP from the **Management Static Addresses**.

**Management Access List**
Created an access list on every network device to restrict the devices allowed to remotely connect to them and through which mechanism.

```text
DSW1(config)#ip access-list standard VTY-ADMIN
DSW1(config-std-nacl)#10 permit 192.168.11.48 0.0.0.7
DSW1(config-std-nacl)#20 deny any log
DSW1(config-std-nacl)#exit
DSW1(config)#line vty 0 4
DSW1(config-line)#access-class VTY-ADMIN in
DSW1(config-line)#transport input ssh
```

**Other devices**: DSW2, ASW1, ASW2, and R1 use the same configuration to restrict remote access.

**SSH Version Configuration**
All network devices are configured with SSH version 2 and keys needed for SSH are created. Additionally, a local user is created that can be used to remotely gain access to the network devices.

```text
DSW1(config)#ip ssh version 2
DSW1(config)#crypto key generate rsa modulus 2048
The name for the keys will be: DSW1.withabran.com

DSW1(config)#username admin privilege 15 secret admin
DSW1(config)#enable secret admin
DSW1(config)#line vty 0 4
DSW1(config-line)#login local
```

**Other devices**: DSW2, ASW1, ASW2, and R1 configure SSH and local users as well.
### Step 14 - NTP
Network time protocol (NTP) is configured on R1 and is used by all the switches to synchronize their time with it.

```text
R1(config)#ntp master 3
R1(config)#ntp source loopback 0
```

R1 is configured with a stratum of 3 and uses the IP assigned to its loopback 0 as the source of the NTP messages.

**Allow NTP Access to Management VLAN**
Switches communicate with the NTP server through their management VLAN, therefore an entry must be added to the `TO-MGMT` ACL to permit NTP reply messages from R1 to go into the Management VLAN.

```text
DSW1(config)#ip access-list extended TO-MGMT
DSW1(config-ext-nacl)#15 permit udp host 10.255.255.1 eq ntp 192.168.11.32 0.0.0.15
```

**Synchronize Time**
Switches synchronize their time with the NTP server running on R1

```text
DSW1(config)#ntp server 10.255.255.1
```

**Other devices**: DSW2, ASW1, and ASW2 synchronize their time with R1 using the same command.
## Verification

| Check                                                | Device                     | Command                              | What proves it works                                                                            |
| ---------------------------------------------------- | -------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------- |
| VLANs exist and ports are assigned                   | All switches               | `show vlan brief`                    | All VLANs active; endpoint ports in the right VLAN                                              |
| Trunks are up with the right native VLAN             | All switches               | `show interfaces trunk`              | Native VLAN 999, allowed VLANs `10,20,30,40,50,99`                                              |
| EtherChannel is bundled                              | DSW1, DSW2                 | `show etherchannel summary`          | Po1 shows `(SU)`, both members `(P)`                                                            |
| Root bridges are split                               | DSW1, DSW2                 | `show spanning-tree root`            | DSW1 root for 10/20/99, DSW2 root for 30/40/50                                                  |
| Clients get addresses                                | PC-SALES, PC-GUEST, PC-ENG | `ip dhcp`                            | Clients receive an IP automatically                                                             |
| Distribution switches can perform inter-VLAN routing | DSW1, DSW2                 | `show ip interface brief`            | Distribution switches have an SVI for the VLANs  for which they can perform inter-VLAN routing. |
| Management SVIs are up                               | All switches               | `show ip interface brief`            | `Vlan99` up/up with the right address                                                           |
| Snooping is building its table                       | ASW1, ASW2                 | `show ip dhcp snooping binding`      | One entry per DHCP client                                                                       |
| Rogue DHCP is blocked                                | ROGUE, PC-ENG              | Power on ROGUE, renew PC-ENG's lease | PC-ENG still gets its address from SRV-WIN                                                      |
| Guests can't reach internal networks                 | PC-GUEST                   | `ping` to PC-ENG and SRV             | Pings fail                                                                                      |
| SSH only from IT admin                               | ADMIN, PC-SALES            | `ssh admin@192.168.11.34`            | ADMIN connects; PC-SALES is refused                                                             |
## Result & Key Learning Outcomes
- Matching each VLAN's HSRP active switch to its spanning-tree root keeps the gateway and the forwarding path on the same switch, so traffic doesn't cross the EtherChannel just to reach its gateway.
- In a redundant design every per-VLAN policy — DHCP relay, ACLs, HSRP — has to exist on **both** distribution switches, or it silently fails whenever the standby is active.
- `passive-interface default` with a single `no passive-interface` on the uplink is the clean way to run OSPF only where neighbors belong, so a host can't inject routes.
- An inbound ACL will break DHCP unless the `bootpc/bootps` exchange is permitted before the denies.
- DHCP snooping only works when the path back to the real server is trusted; proving it with a live rogue server is far more convincing than showing the config alone.
- PAT plus an ISP with no route back into private space is a simple, honest way to test real internet reachability.
## Skills Demonstrated
- VLSM subnetting and addressing design
- VLANs, 802.1Q trunking, and native-VLAN hardening
- Rapid PVST+ with per-VLAN root bridges
- EtherChannel (LACP)
- Inter-VLAN routing with SVIs
- OSPF (routed uplinks, passive interfaces, default-route origination)
- First-hop redundancy with HSRP (preempt and interface tracking)
- NAT/PAT and edge routing
- DHCP relay with a Windows DHCP server
- Access-layer security: port security, BPDU Guard, Root Guard, DHCP snooping, DAI
- ACL design for guest isolation and management restriction
- SSH hardening, VTY ACLs, and NTP
- Structured verification and troubleshooting

## Files
- [All files for this lab](https://github.com/Al3zama1/knowledge/tree/main/Labs/Portfolio/Multi-VLAN%20Office%20Network/files)
