# Enterprise Hospital Network

![Project Status](https://img.shields.io/badge/status-completed-brightgreen)
![Platform](https://img.shields.io/badge/platform-Cisco%20Packet%20Tracer-blue)
![Certification](https://img.shields.io/badge/level-CCNA-informational)
![Focus](https://img.shields.io/badge/focus-routing%20%7C%20switching%20%7C%20security-orange)

## Overview

This project demonstrates the design, implementation, security hardening, high availability, troubleshooting, and formal validation of an enterprise hospital network built in Cisco Packet Tracer.

The environment was designed to simulate a multi-department healthcare organization with redundant core infrastructure, secure VLAN segmentation, centralized services, dynamic routing, Internet redundancy, network monitoring, and a complete Site Acceptance Test.

## Project Objectives

- Design a scalable enterprise hospital network
- Segment clinical, administrative, infrastructure, and guest traffic
- Implement redundant default gateways and Internet paths
- Deploy dynamic routing and inter-VLAN routing
- Protect the access layer against common Layer 2 attacks
- Centralize DHCP, DNS, NTP, Syslog, SNMP, and configuration backups
- Validate the complete deployment through structured acceptance testing

## Architecture

### Core Layer
- 2 × Cisco Catalyst 3560 Layer 3 switches
- Inter-VLAN routing
- HSRP gateway redundancy
- Rapid PVST+ root load balancing
- OSPF Area 0
- Single inter-core 802.1Q trunk for Packet Tracer stability

### Access Layer
- 6 × Cisco Catalyst 2960 access switches
- Dual uplinks to the core switches
- Departmental access VLANs
- Voice VLAN support
- PortFast and BPDU Guard
- Sticky MAC port security
- DHCP Snooping and Dynamic ARP Inspection

### Edge Layer
- 2 × Cisco 2911 routers
- Dual simulated ISP connections
- NAT/PAT
- OSPF default-route advertisement
- Floating static routes for edge failover

## VLAN Plan

| VLAN | Name | Purpose |
|---:|---|---|
| 10 | MGMT | Network management |
| 20 | SERVERS | Production and backup servers |
| 30 | VOICE | IP phones |
| 40 | CCTV | Surveillance systems |
| 50 | BIOMED | Biomedical devices |
| 60 | STAFF-WIFI | Staff wireless access |
| 70 | GUEST-WIFI | Internet-only guest access |
| 80 | IOT-CLOCK | IoT and clock devices |
| 100 | DOCTORS | Doctors' workstations |
| 110 | NURSES | Nursing workstations |
| 120 | LAB | Laboratory systems |
| 130 | PHARMACY | Pharmacy systems |
| 140 | FINANCE | Finance department |
| 150 | ADMIN | Administration |
| 160 | RADIOLOGY | Radiology systems |
| 170 | IT | IT administration |
| 200 | CORE-TRANSIT | Core routing transit |
| 999 | NATIVE-BLACKHOLE | Native/unused-port VLAN |

## Technologies Implemented

### Routing and High Availability
- OSPF single area
- HSRP
- Inter-VLAN routing
- Static and floating static routes
- Equal-cost default-route forwarding
- NAT/PAT
- ISP failover

### Switching
- VLANs
- 802.1Q trunks
- Rapid PVST+
- STP root optimization
- Voice VLANs
- Native VLAN hardening
- Unused-port shutdown

### Security
- Extended ACLs
- Guest Wi-Fi isolation
- SSH-only device management
- Telnet disabled
- Port Security with sticky MAC learning
- DHCP Snooping
- Dynamic ARP Inspection
- PortFast
- BPDU Guard
- Principle of least privilege

### Network Services
- DHCP
- DNS
- EMR application server
- Backup server
- NTP
- Centralized Syslog
- SNMP read-only monitoring
- TFTP configuration backup

## Validation and Acceptance Testing

A structured Site Acceptance Test was completed across the following areas:

| Phase | Validation Area | Result |
|---:|---|---|
| 1 | Physical infrastructure | PASS |
| 2 | Layer 2 switching and security | PASS |
| 3 | Layer 3 routing and NAT/PAT | PASS |
| 4 | High availability and failover | PASS |
| 5 | Enterprise services | PASS |
| 6 | Security policies | PASS |
| 7 | Network management | PASS |
| 8 | Configuration backup and recovery readiness | PASS |

Key tests included:

- Interface and trunk verification
- CDP neighbor mapping
- STP root validation
- VLAN database validation
- Sticky MAC learning and violation enforcement
- DHCP Snooping trust boundaries
- Dynamic ARP Inspection
- OSPF neighbor and routing-table validation
- NAT/PAT translation validation
- HSRP failover and preemption
- Edge-router and ISP failover
- DHCP lease renewal
- DNS resolution
- EMR and backup-server access policies
- Guest network isolation
- SSH management restrictions
- NTP synchronization
- Centralized Syslog
- SNMP read-only configuration
- TFTP backups for all infrastructure devices

## Important Design Decisions

### Single Inter-Core Link
An EtherChannel was initially tested between the core switches. Due to Packet Tracer instability that caused HSRP and OSPF flapping, the final design uses a single FastEthernet0/1 trunk. This stabilized the control plane while preserving the intended architecture.

### SNMP Read-Only Access
Only an SNMP read-only community was configured. No read-write community was used, following the principle of least privilege.

### Guest Isolation
Guest Wi-Fi can access the Internet but is denied access to internal hospital VLANs, servers, and network-management interfaces.

### TFTP in the Lab
TFTP was used because it is well supported in Cisco Packet Tracer and aligns with CCNA-level practice. In production, SCP or SFTP would be preferred.

## Repository Structure

```text
Enterprise-Hospital-Network/
├── README.md
├── LICENSE
├── .gitignore
├── Topology/
├── PacketTracer/
├── Documentation/
├── Configurations/
│   ├── Core-Switches/
│   ├── Access-Switches/
│   └── Edge-Routers/
├── Screenshots/
└── Assets/
```

## Skills Demonstrated

- Enterprise network design
- Cisco routing and switching
- VLAN architecture
- OSPF
- HSRP
- NAT/PAT
- ACL design
- Layer 2 security
- DHCP and DNS
- Network management
- High availability
- Troubleshooting
- Site Acceptance Testing
- Technical documentation

## Portfolio Summary

This project demonstrates the ability to move beyond basic device configuration and deliver a complete engineering lifecycle:

1. Design
2. Implementation
3. Security hardening
4. Troubleshooting
5. Validation
6. Documentation
7. Recovery planning

## Author

**Ibrahim Iddris, CCNA**  
Network Engineering | IT Infrastructure | Systems Administration
