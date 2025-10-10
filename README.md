README.md
# Network Topologies Project

## Overview
This project includes the design and simulation of Bus, Mesh, Star, Ring, Extended Star  and Hybrid topologies in Cisco Packet Tracer. Each topology is configured with IPv4 & IPv6 addressing  and the Hybrid Topology includes VLAN segmentation, a server (HTTP/DNS/DHCP)  and basic security.

---

## Table of Contents
1. [Bus Topology](#bus-topology)
2. [Mesh Topology](#mesh-topology)
3. [Star Topology](#star-topology)
4. [Ring Topology](#ring-topology)
5. [Extended Star Topology](#extended-star-topology)
6. [Hybrid Topology](#hybrid-topology)
7. [GitHub Documentation](#github-documentation)
8. [Video Demonstration](#video-demonstration)

---

## Bus Topology
### Description
- Devices: 4 switches , 4 PCs
- Subnet: 192.168.1.0/24, 2001:DB8:1::/64

### IP Addressing
Refer to the [IP_Tables.xlsx](IP_Tables.xlsx) file.

### Connections
- All PCs are connected to switches in the middle  using Copper Straight-Through cables.

---

## Mesh Topology
### Description
- Devices: 5 PCs and 5 Switches 
- Subnet: 192.168.2.0/24, 2001:DB8:2::/64

### IP Addressing
Refer to the [IP_Tables.xlsx](IP_Tables.xlsx) file.

### Connections
- Each Switch  is connected to every other Switch using Copper Cross-over cables and after the Pcs are connected to each Switch using Copper Straight-Through cables.


---

## Star Topology
### Description
- Devices: 1 Switch, 7 PCs
- Subnet: 192.168.3.0/24, 2001:DB8:3::/64

### IP Addressing
Refer to the [IP_Tables.xlsx](IP_Tables.xlsx) file.

### Connections
- All PCs are connected to a central Switch using Copper Straight-Through cables.



---

## Ring Topology
### Description
- Devices: 6 PCs and 6 switches 
- Subnet: 192.168.4.0/24, 2001:DB8:4::/64

### IP Addressing
Refer to the [IP_Tables.xlsx](IP_Tables.xlsx) file.

### Connections
- Switches  are connected in a closed loop using Copper Cross-over cables and after each switch is connected to the nearest PC using a Copper Straight-Through cables

---

## Extended Star Topology
### Description
- Devices: 5 Switches, 5 PCs
- Subnet: 192.168.5.0/24, 2001:DB8:5::/64

### IP Addressing
Refer to the [IP_Tables.xlsx](IP_Tables.xlsx) file.

### Connections
- PCs are connected to their respective switches using Copper Straight-Through cables.
-  4 Switches  are connected using a Copper Cross-over cable to the central Switch 



---

## Hybrid Topology
### Description
- Devices: 11 Switches, 1 Router, 1 Server, 17 PCs
- VLANs:
  - VLAN 10: Star Topology
  - VLAN 20: Bus Topology
  - VLAN 30: Ring Topology

### IP Addressing
Refer to the [IP_Tables.xlsx](IP_Tables.xlsx) file.

### Router Configuration
```bash
enable
configure terminal
interface gigabitEthernet 0/0
no shutdown
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
ipv6 address 2001:DB8:10::1/64
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
ipv6 address 2001:DB8:20::1/64
interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
ipv6 address 2001:DB8:30::1/64
exit
end


Switches Configuration (VLANs)


### Star Switch 
enable
configure terminal
vlan 10
name StarTopology
interface range fastEthernet 0/1-7
switchport mode access
switchport access vlan 10
interface gigabitEthernet 0/1
switchport mode trunk
exit
end

### Bus Switch 
enable
configure terminal
vlan 20
name BusTopology
interface range fastEthernet 0/1-2
switchport mode access
switchport access vlan 20
interface gigabitEthernet 0/1
switchport mode trunk
exit
end

### Ring Switch 
enable
configure terminal
vlan 30
name RingTopology
interface range fastEthernet 0/1-2
switchport mode access
switchport access vlan 30
interface gigabitEthernet 0/1
switchport mode trunk
exit
end


###Server Configuration (DNS and DHCP)

DNS: Configured to resolve hybridserver to 192.168.10.100 and 2001:DB8:10::100.
DHCP: Pools configured for each VLAN.
DNS Configuration

Go to the Services tab on the Hybrid-Server.
Enable the DNS service.
Add an AAAA record for IPv6:
Name: hybridserver
|Pv6 Address: 2001:DB8:10::100

DHCP Configuration
Go to the Services tab on the Hybrid-Server.
Enable the DHCP service.
Configure DHCP pools for each VLAN:
VLAN 10 (Star):
Default Gateway: 192.168.10.1
Start IP: 192.168.10.10
DNS Server: 192.168.10.100
VLAN 20 (Bus):
Default Gateway: 192.168.20..1
Start IP: 192.168.20.10
DNS Server: 192.168.10.100
VLAN 30 (Ring):
Default Gateway: 192.168.30.1
Start IP: 192.168.30.10
DNS Server: 192.168.10.100

### Basic Security Configuration 
enable secret HybridPassword123
line vty 0 4
password HybridPassword123
login
exit
access-list 10 permit 192.168.10.0 0.0.0.255
access-list 10 permit 192.168.20.0 0.0.0.255
access-list 10 permit 192.168.30.0 0.0.0.255
interface gigabitEthernet 0/0
ip access-group 10 in
exit
end

## Testing Notes
- Use ping to test connectivity between devices.
- Use nslookup to test DNS resolution in the Hybrid Topology.
- Use a web browser to access the HTTP server using the domain name hybridserver.
- 