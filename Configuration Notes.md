# Configuration Notes

## General Notes
- All topologies use Copper Straight-Through cables for PC-to-Switch/Hub connections.
- All topologies use Copper Cross-over cables for Switch-to-Switch connections.
- The Hybrid Topology includes VLAN segmentation, DNS, DHCP and basic security configurations.

---

## Bus Topology
- Devices: 4 Switches  and 4 PCs.
- Connections: All PCs connected to the respective Switch using copper straight through cable and switches used copper cross over cables to connect to each other .
- IPv4 Subnet: 192.168.1.0/24.
- IPv6 Subnet: 2001:DB8:1::/64.
---
## Mesh Topology
- Devices: 5 PCs and 5 Switches 
- Connections: Each switch  connected to every other switch using copper cross over cable and each pc used copper straight through cables to connect to the switches 
- IPv4 Subnet: 192.168.2.0/24.
- IPv6 Subnet: 2001:DB8:2::/64.
---
## Star Topology
- Devices: 1 Switch and 7 PCs.
- Connections: All PCs connected to the central Switch using copper straight through cable 
- IPv4 Subnet: 192.168.3.0/24.
- IPv6 Subnet: 2001:DB8:3::/64.

---
## Ring Topology
- Devices: 6 PCs and 6 Switches 
- Connections: Switches  connected in a closed loop using copper cross over cables  and each PC connected to respective switch using copper straight through wire 
- IPv4 Subnet: 192.168.4.0/24.
- IPv6 Subnet: 2001:DB8:4::/64.
---
## Extended Star Topology
- Devices: 5 Switches and  5 PCs.
- Connections: PCs connected to their respective switches and  switches are  connected in a star configuration connected to the central switch using copper cross over cables 
- IPv4 Subnet: 192.168.5.0/24.
- IPv6 Subnet: 2001:DB8:5::/64.

---

## Hybrid Topology
- Devices: 11 Switches, 1 Router, 1 Server, 17 PCs.
- VLANs:
  - VLAN 10: Star Topology.
  - VLAN 20: Bus Topology.
  - VLAN 30: Ring Topology.
- Router Configuration: Inter-VLAN routing with sub-interfaces.
- Server Configuration: DNS and DHCP services.
- Security Configuration: ACLs, passwords for router and switches.
---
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



---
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

## Testing Notes
- Use ping to test connectivity between devices.
- Use nslookup to test DNS resolution in the Hybrid Topology.
- Use a web browser to access the HTTP server using the domain name hybridserver.
- 