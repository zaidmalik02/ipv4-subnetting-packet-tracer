# ipv4-subnetting-packet-tracer
My first practical CCNA netwroking lab using Cisco Packet Tracer.
# Enterprise Network Design – Cisco Packet Tracer

## Milestone 2: Eight Departmental LANs

### Project Overview
Expanded the initial subnetting project into a small enterprise network consisting of eight independent departmental LANs.

### Network Design
- 8 departmental networks
- 8 Cisco 2960 switches
- 16 end devices (2 PCs per department)
- IPv4 addressing using `/27` subnet masks
- 1 Cisco 2911 router currently connecting two departmental LANs

### IP Addressing
- Starting network: `192.168.50.0/24`
- Subnet mask: `255.255.255.224`
- Number of subnets: 8
- Usable hosts per subnet: 30
- Total departmental LANs: 8

### Implementation
- Created eight separate LANs.
- Assigned IP addresses to all 16 PCs.
- Configured the first two LANs with router connectivity.
- Verified communication between PCs within each LAN.
- Successfully tested communication between the two router-connected LANs.

### Current Learning Scope
This milestone demonstrates:
- IPv4 addressing
- Subnetting based on host requirements
- Network IDs and broadcast addresses
- Switch-based LAN communication
- Basic router connectivity and default gateways

### Future Development
The same enterprise network will be expanded as additional CCNA concepts are learned, including:
- Router-to-router communication
- VLANs and trunking
- Routing protocols
- DHCP
- Network security

**Status:** Milestone 2 saved. Eight departmental LANs implemented.
