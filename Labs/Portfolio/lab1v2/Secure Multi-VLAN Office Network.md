---
tags: [lab]
type: lab
category: portfolio
date: 2026-11-27
video:
---
## Challenge / Objective
Design an office network with six groups: Engineering, Sales, Guests, Servers, Management, and IT. The network must be redundant between switches and at the default gateway, secure at the access layer, and manageable only through SSH. Verify the network to ensure proper connectivity between devices and troubleshoot injected faults.
## Video walkthrough
![](https://www.youtube.com/watch?v=VIDEO_ID)

## Lab Architecture
![[Labs/Portfolio/lab1v2/images/topology.png]]

**Overall Design**
* A two-tier (collapsed core) office network: two distribution switches (DSW1, DSW2) that ac as both core and gateway, two access switches (ASW1, ASW2), one edge router (R1) and a simulated ISP.
* Every access switch connects to both distribution switches. No single link or single switch failure cuts a user off.
* Six VLANs separate Engineering, Sales, Guests, Servers, Management, and the IT admin.
**Layer 2 Redundancy**
* DSW1 and DSW2 are joined by a two-link LACP EtherChannel (Po1) trunk, so one cable failure doesn't break the bundle.
* Rapid PVST+ blocks the redundant uplinks to prevent loops. DSW1 is the root bridge for VLANs 10, 20, and 99, and DSW2 is the root for VLANs 30 and 40, which splits the lead between them.
* PortFast and BPDU Guard on access ports, and Root Guard on the distribution ports facing the access layer, protect the spanning-tree topology from rogue switches.
**Layer 3 and First Hop Redundancy**
* The distribution switches do the inter-VLAN routing with SVIs, not a single router.
* HSRP gives each VLAN a shared virtual gateway address. The active switch matches the spanning-tree root, so traffic takes the shortest path.
* Preempt and uplink tracking make the standby switch take over automatically if the active switch or its link to R1 fails.
**Services**
* A windows server (WINSRV) is the DHCP server for the user VLANs. Both distribution switches relay DHCP to it with `ip helper-address`. 
* Servers and management addresses are static.
* An ubuntu container (SRV) provides syslog and NTP testing.
**Security**
* Port security, DHCP snooping, and Dynamic ARP inspection protect the access layer. A rogue DHCP server (a ROGUE Linux container) is used to prove snooping works.
* A guest ACL on the VLAN 30 SVI lets guests reach DHCP and the internet but blocks every internal VLAN.
* A management ACL on the VLAN 99 SVI allows only the IT VLAN and SSH-only access is restricted by a VTY ACL.
* Unused ports are shutdown and parked in an unused VLAN.
**Management**
* SSH version 2 only, with local users, from the IT admin workstation (PC-ADMIN).
* NTP from R1, syslog to SRV, and read-only SNMP for monitoring.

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

| Endpoint                                                                                          | Port      | VLAN |
| ------------------------------------------------------------------------------------------------- | --------- | ---- |
| PC-ENG (Ubuntu container with an SSH client, to prove SSH is refused from other VLANs)            | ASW1 e0/2 | 10   |
| PC-SALES (VPC)                                                                                    | ASW1 e0/3 | 20   |
| ROGUE (Ubuntu container running dnsmasq as a fake DHCP server, shut down until the security test) | ASW1 e1/0 | 10   |
| PC-GUEST (VPC)                                                                                    | ASW2 e0/2 | 30   |
| SRV (Ubuntu container for syslog and NTP tests)                                                   | ASW2 e0/3 | 40   |
| WINSRV (Windows Server 2019 VM in GNS3 as a DHCP server)                                          | ASW2 e1/1 | 40   |
| ADMIN (Ubuntu container with an SSH client and static IP of 192.168.11.52)                        | ASW2 e1/0 | 50   |

## Tools & Technologies
GNS3 · Cisco IOS · VLANs · Rapid PVSP · EtherChannel · STP · Port Security · DHCP Snooping · DAI · SSH · FHRP · SVIs

## What I Implemented
- [[#Step 1 – Base Configuration|Base Configuration]]: Configured network devices with a hostname, domain name, login banner, assigned interface descriptions, disabled unused ports and parked them in a designed VLAN.
- [[#Step 2 – VLSM Addressing Plan|VLSM Addressing Plan]]:  Subnetted the given address block with VLSM and document every VLAN, gateway, and range.
- [[#Step 3 – VLANs, Trunks, and Native VLAN|VLANs, Trunks, and Native VLAN]]:  Configured access ports, 802.1Q trunks, a custom native VLAN, parked unused ports, configured allowed VLANs on trunks, and disabled DTP.
- [[#Step 4 – EtherChannel (LACP)|EtherChannel (LACP)]]:  Bundled the distribution uplinks into a LACP EtherChannel.
- [[#Step 5 – Spanning Tree|Spanning Tree (PVST+)]]:  Configured Rapid PVST+ with a different root bridge per VLAN to load-balance traffic between both distribution switches.
- [[#Step 6 – Inter-VLAN Routing|Inter-VLAN Routing]]:  Configured Rapid PVST+ with a different root bridge per VLAN to load-balance traffic between both distribution switches.



## Implementation
> [!tip] How to read the configs
> Each step names the device it was configured on, and the prompt in every code block shows the device and the mode. When the same configuration applies to several devices, one device is shown in full. The others follow the same pattern: take their interface numbers from the **Network links** and **Client devices** tables, and their VLANs and addresses from the **VLSM addressing plan**.

### Step 1 – Base Configuration
**Configured on**: all network devices. **Shown**: DSW1

Before any switching or routing, every device gets the same baseline configuration: hostname, domain, legal login banner, assign descriptions to every connected port, and all unused ports are shutdown.

DSW1:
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
**Other devices**: DSW2, ASW1, ASW2, R1, and ISP get the same commands with their own hostname. Each interface description names the neighbor at the other end of the link from the **Network Links** table (for example, ASW1 e0/0 is `R1-E0/0`). On the access switches, ports facing endpoints are described after the client from the **Client Devices** table (for example, ASW1 e0/2 `PC-ENG`). ASW1's e1/0 port is not given a description and remains active on purpose to carry out a rogue attack during the security section of this lab.

**Why**:
* **Hostname**: shows up in the prompt, logs, CDP, and helps determine which device you're on.
* **Interface descriptions** name the device and port at the other end of each link, which can help when troubleshooting.
* **Domain name** is needed to generate the RSA keys needed for SSH.
* **The banner** warns that access is restricted, a standard requirement on managed devices.
* **Shutting down unused ports** means nobody can plug in a spare port to gain access to the network.
### Step 2 – VLSM Addressing Plan
Given the `192.168.10.0/23` IP address, I sized each subnet for its required host count from largest to smallest. Every subnet needs room for its hosts, SVIs, and the shared virtual default gateway.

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
Free for growth: `192.168.11.56 - 192.168.11.255`

**Subnet Wildcard Masks**
The wildcard masks were calculated using the subnet table above. They will be used during the ACL creatin process.

| VLAN | Subnet            | Wildcard Mask |
| ---- | ----------------- | ------------- |
| 10   | 192.168.10.0/25   | 0.0.0.127     |
| 20   | 192.168.10.192/26 | 0.0.0.63      |
| 30   | 192.168.10.128/26 | 0.0.0.63      |
| 40   | 192.168.11.0/27   | 0.0.0.31      |
| 50   | 192.168.11.48/29  | 0.0.0.7       |
| 99   | 192.168.11.32/28  | 0.0.0.15      |
Wildcard masks behave opposite to subnet masks. In a subnet mask, all 1 bits must match and the opposite is true for wildcard masks where all 0 bits must match. A quick way to calculate the wildcard mask is to simply subtract the network address from the broadcast address. For example, for `192.168.10.0/25` the wildcard mask is `0.0.0.127` because 127 - 0 is equal to 127. The wildcard mask means that the first 3 octets must match exactly and on the last octet only the first bit must match. The 127 is the largest value of the last 7 remaining bits that can be any value.

**Static Addresses**

| Device   | VLAN | Address       | Gateway (HSRP Virtual IP) |
| -------- | ---- | ------------- | ------------------------- |
| DSW1     | 99   | 192.168.11.34 | 192.168.11.33             |
| DSW2     | 99   | 192.168.11.35 | 192.168.11.33             |
| ASW1     | 99   | 192.168.11.36 | 192.168.11.33             |
| ASW2     | 99   | 192.168.11.37 | 192.168.11.33             |
| PC-ADMIN | 50   | 192.168.11.52 | 192.168.11.49             |
| SRV      | 40   | 192.168.11.10 | 192.168.11.1              |
| WINSRV   | 40   | 192.168.11.11 | 192.168.11.1              |
**DSW1 and DSW2 SVI Static Addresses**

| Device | VLAN 10      | VLAN 20        | VLAN 30        | VLAN 40      | VLAN 50       | VLAN 99       |
| ------ | ------------ | -------------- | -------------- | ------------ | ------------- | ------------- |
| DSW1   | 192.168.10.2 | 192.168.10.194 | 192.168.10.130 | 192.168.11.2 | 192.168.11.50 | 192.168.11.34 |
| DSW2   | 192.168.10.3 | 192.168.10.195 | 192.168.10.131 | 192.168.11.3 | 192.168.11.51 | 192.168.11.35 |

### Step 3 – VLANs, Trunks, and Native VLAN
**Configured on**: DSW1, DSW2, ASW1, ASW2. **Shown**: (VLANs and trunks), ASW1 (access ports)

**VLANS**: All switches are configured with the same VLANs and VTP is set to transparent so switches never learn or overwrite VLANs from each other.

```text
DSW1> enable
DSW1#configure terminal
DSW1(config)#vtp mode transparent
Setting device to VTP Transparent mode for VLANS.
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

**Trunk ports**: all links between switches are configured as a trunk ports. On DSW1 that's the two links to DSW2 (`e0/1-2`) and the links to both access switches (`e0/3, e1/0`).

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

**Other switches**: use the same trunk commands on each switch's trunk ports from the **Network Links** table. DS2 (`e0/1-2, e0/3, e1/0`), ASW1 (`e0/0-1`) , ASW2 (`e0/0-1`).

Switch ports that connect to client devices are locked to a single VLAN

```text
ASW1> enable
ASW1# configure terminal
ASW1(config)# interface range e0/2, e1/0
ASW1(config-if-range)# switchport mode access
ASW1(config-if-range)# switchport access vlan 10
ASW1(config-if-range)# switchport nonegotiate
ASW1(config-if-range)# interface e0/3
ASW1(config-if)# switchport mode access
ASW1(config-if)# switchport access vlan 20
ASW1(config-if)# switchport nonegotiate
```

**ASW2** : the same commands, with the ports and VLANs from the **Client Devices** table(e0/2 VLAN 30, e0/3 VLAN 40, e1/1 VLAN 40, e1/0 VLAN 50).

**Unused ports**: are moved into the parking VLAN and kept shutdown.

```text
ASW1> enable
ASW1# configure terminal
ASW1(config)# interface range e1/1-3, e2/0-3, e3/0-3
ASW1(config-if-range)# switchport mode access
ASW1(config-if-range)# switchport access vlan 998
ASW1(config-if-range)# shutdown
```
**Other switches**: the same commands to park every unused port.

**Why**:
- **An unused native VLAN** that isn’t in the allowed list means nothing can cross a trunk untagged, which closes off double-tagging VLAN-hopping attacks.
- **`switchport nonegotiate`** disables DTP, so no port can negotiate itself into a trunk. It only works once the port is hard-set to trunk or access mode, so it comes after `switchport mode`.
- **VTP transparent mode** stops a switch with a higher revision number from wiping the VLAN database.
- **Parking unused ports in VLAN 998**, which isn’t allowed on any trunk, means a spare port enabled by mistake still can’t reach anything.
### Step 4 – EtherChannel (LACP)
**Configured on**: DSW1 and DSW2. **Shown**: DSW1.

Both links between DSW1 and DSW2 (`e0/1-2`) form one logical link, therefore spanning tree doesn't block one of them.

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

**DSW2**: identical configuration on its `e0/1-2` ports.
### Step 5 – Spanning Tree
**Configured on**: all four switches  with DSW1 and DSW2 as the root bridges. **Shown**: DSW1 and DSW2

```text
DSW1> enable
DSW1# configure terminal
DSW1(config)# spanning-tree mode rapid-pvst
DSW1(config)# spanning-tree vlan 10,20,99 root primary
DSW1(config)# spanning-tree vlan 30,40,50 root secondary
DSW1(config)# end
```

```text
DSW2> enable
DSW2# configure terminal
DSW2(config)# spanning-tree mode rapid-pvst
DSW2(config)# spanning-tree vlan 30,40,50 root primary
DSW2(config)# spanning-tree vlan 10,20,99 root secondary
```

**ASW1 and ASW2**: only `spanning-tree mode rapid-pvstp` because they should never become root.

**Why**: With a single root, each access switch blocks one uplink for every VLAN, so half the bandwidth sits idle. Splitting roots means each uplink forwards for some VLANs and stays as the backup for the others. Each distribution switch is also the secondary root for the other’s VLANs, so if one fails the other takes over.
### Step 6 – Inter-VLAN Routing

```text
DSW1> enable
DSW1(config)#ip routing

DSW1(config)#interface vlan 10
*Nov 29 23:58:08.218: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan10, changed state to down
DSW1(config-if)#ip address 192.168.10.2 255.255.255.128
DSW1(config-if)#no shutdown
*Nov 29 23:58:31.641: %LINK-3-UPDOWN: Interface Vlan10, changed state to up
*Nov 29 23:58:32.662: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan10, changed state to up

DSW1(config-if)#interface vlan 20
*Nov 29 23:58:08.218: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan20, changed state to down
DSW1(config-if)#ip address 192.168.10.194 255.255.255.192
DSW1(config-if)#no shutdown
*Nov 30 00:05:00.250: %LINK-3-UPDOWN: Interface Vlan20, changed state to up
*Nov 30 00:05:01.264: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan20, changed state to up

DSW1(config)#interface vlan 30
*Nov 30 00:05:55.796: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan30, changed state to down
DSW1(config-if)#ip address 192.168.10.130 255.255.255.192
DSW1(config-if)#no shutdown
*Nov 30 00:06:54.685: %LINK-3-UPDOWN: Interface Vlan30, changed state to up
*Nov 30 00:06:55.702: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan30, changed state to up

DSW1(config)#interface vlan 40
*Nov 30 00:09:04.808: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan40, changed state to down
DSW1(config-if)#ip address 192.168.11.2 255.255.255.224
DSW1(config-if)#no shutdown
*Nov 30 00:10:03.738: %LINK-3-UPDOWN: Interface Vlan40, changed state to up
*Nov 30 00:10:04.748: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan40, changed state to up

DSW1(config)#interface vlan 50
*Nov 30 00:10:46.043: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan50, changed state to down
DSW1(config-if)#ip address 192.168.11.50 255.255.255.248
DSW1(config-if)#no shutdown
*Nov 30 00:11:37.583: %LINK-3-UPDOWN: Interface Vlan50, changed state to up
*Nov 30 00:11:38.593: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan50, changed state to up

DSW1(config)#interface vlan 99
*Nov 30 00:12:13.398: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan99, changed state to down
DSW1(config-if)#ip address 192.168.11.34 255.255.255.240
DSW1(config-if)#no shutdown
*Nov 30 00:13:09.027: %LINK-3-UPDOWN: Interface Vlan99, changed state to up
*Nov 30 00:13:10.057: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan99, changed state to up

DSW1(config)#interface e0/0
DSW1(config-if)#no switchport
*Nov 30 00:17:19.396: %LINK-3-UPDOWN: Interface Ethernet0/0, changed state to up
*Nov 30 00:17:20.413: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/0, changed state to up
DSW1(config-if)#ip address 10.255.0.2 255.255.255.252

DSW1(config)#router ospf 1
DSW1(config-router)#router-id 1.1.1.1
DSW1(config-router)#network 10.255.0.0 0.0.0.3 area 0
DSW1(config-router)#network 192.168.10.0 0.0.1.255 area 0
DSW1(config-router)#passive-interface default
DSW1(config-router)#no passive-interface e0/0

```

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


```text
DSW2(config)#ip routing

DSW2(config)#interface vlan 10
*Nov 30 00:56:34.025: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan10, changed state to down
DSW2(config-if)#ip address 192.168.10.3 255.255.255.128
DSW2(config-if)#no shutdown
*Nov 30 00:57:34.725: %LINK-3-UPDOWN: Interface Vlan10, changed state to up
*Nov 30 00:57:35.730: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan10, changed state to up

DSW2(config-if)#interface vlan 20
*Nov 30 00:57:51.674: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan20, changed state to down
DSW2(config-if)#ip address 192.168.10.195 255.255.255.192
DSW2(config-if)#no shutdown
*Nov 30 00:58:26.615: %LINK-3-UPDOWN: Interface Vlan20, changed state to up
*Nov 30 00:58:27.640: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan20, changed state to up

DSW2(config-if)#interface vlan 30
*Nov 30 00:58:42.117: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan30, changed state to down
DSW2(config-if)#ip address 192.168.10.131 255.255.255.192
DSW2(config-if)#no shutdown
*Nov 30 00:59:23.167: %LINK-3-UPDOWN: Interface Vlan30, changed state to up
*Nov 30 00:59:24.167: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan30, changed state to up

DSW2(config-if)#interface vlan 40
*Nov 30 00:59:39.527: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan40, changed state to down
DSW2(config-if)#ip address 192.168.11.3 255.255.255.224
DSW2(config-if)#no shutdown
*Nov 30 01:00:01.128: %LINK-3-UPDOWN: Interface Vlan40, changed state to up
*Nov 30 01:00:02.151: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan40, changed state to up

DSW2(config-if)#interface vlan 50
DSW2(config-if)#ip address
*Nov 30 01:00:12.554: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan50, changed state to down
DSW2(config-if)#ip address 192.168.11.51 255.255.255.248
DSW2(config-if)#no shutdown
*Nov 30 01:01:41.258: %LINK-3-UPDOWN: Interface Vlan50, changed state to up
*Nov 30 01:01:42.268: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan50, changed state to up

DSW2(config-if)#interface vlan 99
*Nov 30 01:01:51.246: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan99, changed state to down
DSW2(config-if)#ip address 192.168.11.35 255.255.255.240
DSW2(config-if)#no shutdown
*Nov 30 01:02:11.384: %LINK-3-UPDOWN: Interface Vlan99, changed state to up
*Nov 30 01:02:12.394: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan99, changed state to up

DSW2(config)#interface e0/0
DSW2(config-if)#no switchport
*Nov 30 01:10:25.484: %LINK-3-UPDOWN: Interface Ethernet0/0, changed state to up
*Nov 30 01:10:26.508: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/0, changed state to up
DSW2(config-if)#ip address 10.255.0.6 255.255.255.252


DSW2(config)#router ospf 1
DSW2(config-router)#router-id 2.2.2.2
DSW2(config-router)#network 10.255.0.4 0.0.0.3 area 0
DSW2(config-router)#network 192.168.10.0 0.0.1.255 area 0
DSW2(config-router)#passive-interface default
DSW2(config-router)#no passive-interface e0/0

```
### Step 7 – First Hop Redundancy

```text
DSW1(config)#track 1 interface Ethernet 0/0 line-protocol

DSW1(config)#interface vlan 10
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 10 ip 192.168.10.1
DSW1(config-if)#standby 10 priority 110
DSW1(config-if)#s
*Nov 30 03:20:06.738: %HSRP-5-STATECHANGE: Vlan10 Grp 10 state Standby -> Active
DSW1(config-if)#standby 10 preempt
DSW1(config-if)#standby 10 track 1 decrement 20

DSW1(config)#interface vlan 20
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 20 ip 192.168.10.193
DSW1(config-if)#standby 20 priority 110
DSW1(config-if)#standby 20 preempt
DSW1(config-if)#standby 20 track 1 decrement 20
*Nov 30 03:26:50.781: %HSRP-5-STATECHANGE: Vlan20 Grp 20 state Standby -> Active
DSW1(config-if)#standby 20 track 1 decrement 20

DSW1(config)#interface vlan 30
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 30 ip 192.168.10.129
DSW1(config-if)#standby 30 preempt
DSW1(config-if)#standby 30 track 1 decrement
*Nov 30 03:29:53.631: %HSRP-5-STATECHANGE: Vlan30 Grp 30 state Standby -> Active2
DSW1(config-if)#standby 30 track 1 decrement 20

DSW1(config)#interface vlan 40
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 40 ip 192.168.11.1
DSW1(config-if)#standby 40 preempt
*Nov 30 03:31:35.110: %HSRP-5-STATECHANGE: Vlan40 Grp 40 state Standby -> Active
DSW1(config-if)#standby 40 track 1 decrement 20

DSW1(config)#interface vlan 50
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 50 ip 192.168.11.49
DSW1(config-if)#standby 50 preempt
DSW1(config-if)#standby 50 track
*Nov 30 03:33:11.601: %HSRP-5-STATECHANGE: Vlan50 Grp 50 state Standby -> Active
DSW1(config-if)#standby 50 track 1 decrement 20

DSW1(config)#interface vlan 99
DSW1(config-if)#standby version 2
DSW1(config-if)#standby 99 ip 192.168.11.33
DSW1(config-if)#standby 99 priority 110
DSW1(config-if)#standby 99 preempt
DSW1(config-if)#standby 99 track 1 decrement 20
*Nov 30 03:34:46.384: %HSRP-5-STATECHANGE: Vlan99 Grp 99 state Standby -> Active
```

```text
DSW2(config)#track 1 interface ethernet 0/0 line-protocol

DSW2(config)#interface vlan 10
DSW2(config-if)#standby version 2
DSW2(config-if)#standby 10 ip 192.168.10.1
DSW2(config-if)#standby 10 preempt
DSW2(config-if)#standby 10 track 1 decrement 20

DSW2(config)#interface vlan 20
DSW2(config-if)#standby version 2
DSW2(config-if)#standby 20 ip 192.168.10.193
DSW2(config-if)#standby 20 preempt
DSW2(config-if)#standby 20 track 1 decrement 20
DSW2(config-if)#
*Nov 30 03:44:26.069: %HSRP-5-STATECHANGE: Vlan20 Grp 20 state Speak -> Standby

DSW2(config)#interface vlan 30
DSW2(config-if)#standby version 2
DSW2(config-if)#standby 30 ip 192.168.10.129
DSW2(config-if)#standby 30 priority 110
DSW2(config-if)#standby 30 preempt
DSW2(config-if)#
*Nov 30 03:45:23.807: %HSRP-5-STATECHANGE: Vlan30 Grp 30 state Speak -> Active
DSW2(config-if)#standby 30 track 1 decrement 20

DSW2(config)#interface vlan 40
DSW2(config-if)#standby version 2
DSW2(config-if)#standby 40 ip 192.168.11.1
DSW2(config-if)#standby 40 priority 110
DSW2(config-if)#standby 40 preempt
DSW2(config-if)#standby
*Nov 30 03:46:41.102: %HSRP-5-STATECHANGE: Vlan40 Grp 40 state Speak -> Active
DSW2(config-if)#standby 40 track 1 decrement 1\20

DSW2(config)#interface vlan 50
DSW2(config-if)#standby version 2
DSW2(config-if)#standby 50 ip 192.168.11.49
DSW2(config-if)#standby 50 priority 110
DSW2(config-if)#standby 50 preempt
DSW2(config-if)#standby
*Nov 30 03:47:50.767: %HSRP-5-STATECHANGE: Vlan50 Grp 50 state Speak -> Active
DSW2(config-if)#standby 50 track 1 decrement 20

DSW2(config)#interface vlan 99
DSW2(config-if)#standby version 2
DSW2(config-if)#standby 99 ip 192.168.11.33
DSW2(config-if)#standby 99 preempt
DSW2(config-if)#standby 99 track 1 decrement 20
DSW2(config-if)#
*Nov 30 03:50:00.082: %HSRP-5-STATECHANGE: Vlan99 Grp 99 state Speak -> Standby
DSW2(config-if)#
```

**What is does**
* **Active switch**: Each VLAN's active switch matches its spanning-tree root. DS1 handles 10, 20, 99, and DSW2 handles 30, 40, 50.
* **Preempt**: A switch with a higher priority takes the role back after it recovers.
* **Tacking** if a switch's link to R1 (e0/0) goes down, its priority drops by 20, which makes the other switch the higher one and moves the active role.
* **HSRP v2** Version 2 has to be set on every SVI that uses it and the same on both switches.

**Check it**
- **Roles:** Run `show standby brief` on both. Each VLAN should show one Active and one Standby, and the active switch should match the table above.
- **Tracking:** `show track 1` should show the object as Up.
- **Failover:** From a client, start a continuous ping to 192.0.2.1 (this needs step 7 to be done). Shut e0/0 on the active switch, and you should lose a few pings and then recover.
### Step 8 – Edge and Internet Access

```text
R1(config)#interface e0/2
R1(config-if)#ip address 198.51.100.2 255.255.255.252
R1(config-if)#no shutdown
*Nov 30 01:55:04.065: %LINK-3-UPDOWN: Interface Ethernet0/2, changed state to up
*Nov 30 01:55:05.097: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/2, changed state to up

R1(config)#ip route 0.0.0.0 0.0.0.0 ethernet 0/2 198.51.100.1
```

```text
ISP(config)#interface e0/0
ISP(config-if)#ip address 198.51.100.1 255.255.255.252
ISP(config-if)#no shutdown
*Nov 30 01:59:55.349: %LINK-3-UPDOWN: Interface Ethernet0/0, changed state to up
*Nov 30 01:59:56.358: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/0, changed state to up

ISP(config)#interface loopback 0
*Nov 30 02:08:18.171: %LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback0, changed state to up
ISP(config-if)#ip address 192.0.2.1 255.255.255.255

```

```text
R1(config-if)#interface range e0/0-1
R1(config-if)#ip nat inside

R1(config)#interface e0/2
R1(config-if)#ip nat outside

R1(config)#ip access-list standard NAT-INSIDE
R1(config-std-nacl)#permit 192.168.10.0 0.0.1.255
R1(config)ip nat inside source list NAT-INSIDE interface e0/2 overload

```

- **Already configured:** The IPs on e0/0 and e0/1 are done from step 5, so only `ip nat inside` is new on those two.
- **Wildcard:** `192.168.10.0 0.0.1.255` covers 192.168.10.0 through 192.168.11.255, which is all six VLANs.
- **`overload`:** This is what makes it PAT, with many inside hosts sharing the one e0/2 address.
- **Removing `always`:** The last two lines drop `always`, and `default-information originate` then only advertises while the static route exists.
### Step 9 – DHCP

![[dhcp-scopes.png]]

**Configured static IPs for servers and admin-pc**


```text
DSW1(config)#interface vlan 10
DSW1(config-if)#ip helper-address 192.168.11.11

```

```text
PC-SALES > ip dhcp
DORA IP 192.168.10.196/26 GW 192.168.10.193


PC-GUEST> ip dhcp
DORA IP 192.168.10.132/26 GW 192.168.10.129


PC-ENG:~# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
298: eth0@if299: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 02:42:09:75:f0:00 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 192.168.10.4/25 scope global eth0
       valid_lft forever preferred_lft forever

PC-ENG:~# ip route
default via 192.168.10.1 dev eth0 metric 498
192.168.10.0/25 dev eth0 proto kernel scope link src 192.168.10.4

```
### Step 10 - Security

**Rogue attack simulation**

Create `/etc/dnsmasq-rogue.conf` with the following content:

```text
port=0
interface=eth0
bind-interfaces
dhcp-range=192.168.10.100,192.168.10.110,255.255.255.128,12h
dhcp-option=option:router,192.168.10.126
dhcp-option=option:dns-server,192.168.10.126
log-dhcp
```

Run the the foreground:

```text
dnsmasq --conf-file=/etc/dnsmasq-rogue.conf --no-daemon
```

```text
dnsmasq-dhcp: 2184855102 DHCPREQUEST(eth0) 192.168.10.105 02:42:09:75:f0:00
dnsmasq-dhcp: 2184855102 tags: eth0
dnsmasq-dhcp: 2184855102 DHCPACK(eth0) 192.168.10.105 02:42:09:75:f0:00
dnsmasq-dhcp: 2184855102 requested options: 1:netmask, 3:router, 6:dns-server, 12:hostname,
```

```text
PC-ENG:~# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
581: eth0@if582: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 02:42:09:75:f0:00 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 192.168.10.105/25 brd 192.168.10.127 scope global eth0
       valid_lft forever preferred_lft forever
PC-ENG:~#
PC-ENG:~# ip route
default via 192.168.10.126 dev eth0 metric 781
192.168.10.0/25 dev eth0 proto kernel scope link src 192.168.10.105
PC-ENG:~#

```


```text
ASW1# configure terminal
ASW1(config)# interface range e0/2-3, e1/0
ASW1(config-if-range)# spanning-tree portfast
ASW1(config-if-range)# spanning-tree bpduguard enable
ASW1(config-if-range)# switchport port-security
ASW1(config-if-range)# switchport port-security maximum 2
ASW1(config-if-range)# switchport port-security mac-address sticky
ASW1(config-if-range)# switchport port-security violation restrict

ASW2(config)#interface range e0/2-3,e1/0-1
ASW2(config-if-range)#spanning-tree portfast
ASW2(config-if-range)#spanning-tree bpduguard enable
ASW2(config-if-range)#switchport port-security
ASW2(config-if-range)#switchport port-security maximum 2
ASW2(config-if-range)#switchport port-security mac-address sticky
ASW2(config-if-range)#switchport port-security violation restrict

```


```text
DSW1# configure terminal
DSW1(config)# interface range e0/3, e1/0
DSW1(config-if-range)# spanning-tree guard root
```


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

```text
PC-ENG:~# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
583: eth0@if584: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 02:42:09:75:f0:00 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 192.168.10.4/25 scope global eth0
       valid_lft forever preferred_lft forever
PC-ENG:~#
PC-ENG:~# ip route
default via 192.168.10.1 dev eth0 metric 783
192.168.10.0/25 dev eth0 proto kernel scope link src 192.168.10.4
```

### ACL

guest acl 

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




DSW2(config)#ip access-list extended GUEST-IN
DSW2(config-ext-nacl)#10 permit udp any eq bootpc any eq bootps
DSW2(config-ext-nacl)#20 ip any 192.168.10.0 0.0.0.127
                         ^
% Invalid input detected at '^' marker.

DSW2(config-ext-nacl)#20 deny ip any 192.168.10.0 0.0.0.127
DSW2(config-ext-nacl)#30 deny ip any 192.168.10.192 0.0.0.63
DSW2(config-ext-nacl)#40 deny ip any 192.168.11.0 0.0.0.31
DSW2(config-ext-nacl)#50 deny ip any 192.168.11.48 0.0.0.7
DSW2(config-ext-nacl)#60 deny ip any 192.168.11.32 0.0.0.15
DSW2(config-ext-nacl)#65 deny ip any 10.255.0.0 0.0.255.255
DSW2(config-ext-nacl)#70 permit ip any any
DSW2(config-ext-nacl)#interface vlan 30
DSW2(config-if)#ip access-group GUEST-IN in

```

```text
DSW1(config)#ip access-list extended TO-MGMT
DSW1(config-ext-nacl)#10 permit ip 192.168.11.48 0.0.0.7 192.168.11.32 0.0.0.15
DSW1(config-ext-nacl)#30 deny ip any any log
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



DSW2(config)#ip access-list extended TO-MGMT
DSW2(config-ext-nacl)#10 permit ip 192.168.11.48 0.0.0.7 192.168.11.32 0.0.0.15
DSW2(config-ext-nacl)#30 deny ip any any log
DSW2(config-ext-nacl)#interface vlan 99
DSW2(config-if)#ip access-group TO-MGMT out
DSW2(config-if)#exit


DSW2(config)#ip access-list extended BLOCK-MGMT
DSW2(config-ext-nacl)#10 deny ip any 192.168.11.32 0.0.0.15
DSW2(config-ext-nacl)#20 permit ip any any
DSW2(config-ext-nacl)#interface vlan 10
DSW2(config-if)#ip access-group BLOCK-MGMT in
DSW2(config-if)#interface vlan 20
DSW2(config-if)#ip access-group BLOCK-MGMT in
DSW2(config-if)#interface vlan 40
DSW2(config-if)#ip access-group BLOCK-MGMT iN
```

```text
ASW1(config)#interface vlan 99
ASW1(config-if)#ip address 192.168.11.36 255.255.255.240
ASW1(config-if)#no shutdown
ASW1(config-if)#exit
ASW1(config)#no ip routing 
ASW1(config)#ip default-gateway 192.168.11.33

ASW2(config)#interface vlan 99
ASW2(config-if)#ip address 192.168.11.37 255.255.255.240
ASW2(config)#interface vlan 99
ASW2(config-if)#exit
ASW2(config)#no ip routing
ASW2(config)#ip default-gateway 192.168.11.33
```

```text
PC-SALES> ping 192.168.11.35

*192.168.10.194 icmp_seq=1 ttl=255 time=2.648 ms (ICMP type:3, code:13, Communication administratively prohibited)

PC-ADMIN:~# ping 192.168.11.35
PING 192.168.11.35 (192.168.11.35) 56(84) bytes of data.
64 bytes from 192.168.11.35: icmp_seq=1 ttl=255 time=3.83 ms
64 bytes from 192.168.11.35: icmp_seq=2 ttl=255 time=2.51 ms

```

### Management

```text
DSW1(config)#ip access-list standard VTY-ADMIN
DSW1(config-std-nacl)#10 permit 192.168.11.48 0.0.0.7
DSW1(config-std-nacl)#20 deny any log
DSW1(config-std-nacl)#exit
DSW1(config)#line vty 0 4
DSW1(config-line)#access-class VTY-ADMIN in
DSW1(config-line)#transport input ssh
DSW1(config-line)#

DSW2(config)#ip access-list standard VTY-ADMIN
DSW2(config-std-nacl)#10 permit 192.168.11.48 0.0.0.7
DSW2(config-std-nacl)#20 deny any log
DSW2(config-std-nacl)#exit
DSW2(config)#line vty 0 4
DSW2(config-line)#access-class VTY-ADMIN in
DSW2(config-line)#transport input ssh
```

```text
DSW1(config)#ip ssh version 2
DSW1(config)#crypto key generate rsa modulus 2048
The name for the keys will be: DSW1.withabran.com

DSW1(config)#username admin privilege 15 secret admin
DSW1(config)#enable secret admin
DSW1(config)#line vty 0 4
DSW1(config-line)#login local

DSW2(config)#ip ssh version 2
DSW2(config)#crypto key generate rsa modulus 2048
The name for the keys will be: DSW2.withabran.com

DSW2(config)#username admin privilege 15 secret admin
DSW2(config)#enable secret admin
DSW2(config)#line vty 0 4
DSW2(config-line)#login local

ASW1(config)#ip ssh version 2
ASW1(config)#crypto key generate rsa modulus 2048
The name for the keys will be: ASW1.withabran.com

ASW1(config)#username admin privilege 15 secret admin
ASW1(config)#enable secret admin
ASW1(config)#line vty 0 4
ASW1(config-line)#login local

ASW2(config)#ip ssh version 2
ASW2(config)#crypto key generate rsa modulus 2048
The name for the keys will be: ASW2.withabran.com

ASW2(config)#username admin privilege 15 secret admin
ASW2(config)#enable secret admin
ASW2(config)#line vty 0 4
ASW2(config-line)#login local


R1(config)#ip domain-name withabran.com
R1(config)#crypto key generate rsa modulus 2048
The name for the keys will be: R1.withabran.com
R1(config)#ip ss version 2


R1(config)#username admin privilege 15 secret admin
R1(config)#enable secret admin

R1(config)#ip access-list standard VTY-ADMIN
R1(config-std-nacl)#10 permit 192.168.11.48 0.0.0.7
R1(config-std-nacl)#20 deny any log

R1(config)#line vty 0 4
R1(config-line)#access-class VTY-ADMIN in
R1(config-line)#login local
R1(config-line)#transport input ssh

R1(config)#interface loopback 0
R1(config-if)#ip address 192
*Dec  2 02:29:54.743: %LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback0, changed state to up
R1(config-if)#ip address 10.255.255.1 255.255.255.255




```
## Verification
Show the key `show` commands and explain what in the output proves it works.

```text
! paste show command output here
```

## Troubleshooting

### Fault 1 – Short name
**Symptom:** What you noticed.
**Cause:** What was actually wrong.
**Fix:** What you changed, and how you confirmed it worked.

```text
! relevant output or config
```

## Result & Key Learning Outcomes
- 
- 

## Skills Demonstrated
- 
- 

## Files
- [All files for this lab](https://github.com/al3zama1/knowledge/tree/main/Labs/Portfolio/LAB-FOLDER/files)
