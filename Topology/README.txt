
# Enterprise Hospital Network Topology

This folder contains the network topology and supporting design artifacts for the **Enterprise Hospital Network** project.

These files provide the architectural foundation of the network, illustrating how devices, network segments, and addressing schemes are organized to deliver a secure, scalable, and highly available enterprise infrastructure.

---

# Folder Contents

| File | Description |
|------|-------------|
| **Enterprise_Hospital_Network_Topology.pkt** | Cisco Packet Tracer project containing the complete enterprise hospital network implementation. |
| **Logical_Topology.png** | Logical network diagram illustrating Layer 2 and Layer 3 connectivity between network devices. |
| **Physical_Topology.png** | Physical layout of routers, switches, servers, wireless access points, and end-user devices. |
| **IP_Addressing_Plan.pdf** | Complete IPv4 addressing plan, including VLAN subnets, HSRP virtual gateways, routed links, and infrastructure addressing. |
| **VLAN_Design_Table.pdf** | VLAN numbering, departmental assignments, subnet allocation, and network segmentation strategy. |
| **Device_Naming_Convention.pdf** | Standard naming convention used for routers, switches, servers, wireless devices, and endpoints throughout the project. |

---

# Network Architecture

The Enterprise Hospital Network follows the Cisco Hierarchical Network Design Model consisting of:

- Internet Service Provider (ISP)
- Dual Edge Routers
- Dual Core Layer Switches
- Six Access Layer Switches
- Centralized Server Infrastructure
- Wireless Access Points
- Departmental End Devices
- Network Printers
- IP Phones

The architecture provides:

- High Availability
- Network Redundancy
- Secure Network Segmentation
- Simplified Network Management
- Enterprise Scalability
- Reliable Internet Connectivity

---

# Network Design Highlights

The topology incorporates the following enterprise networking technologies:

### Layer 2

- VLAN Segmentation
- 802.1Q Trunking
- Rapid PVST+
- Port Security
- Sticky MAC Address Learning

### Layer 3

- Inter-VLAN Routing
- OSPF Dynamic Routing
- HSRP Gateway Redundancy
- Default Route Propagation

### Enterprise Services

- DHCP
- DNS
- NAT/PAT
- SSH
- Syslog
- SNMP
- NTP
- TFTP

### Security

- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Port Security
- Native VLAN 999
- Secure Remote Management (SSH)

---

# Design Principles

The network was designed using the following principles:

- High Availability through HSRP gateway redundancy
- Dynamic routing using OSPF
- Department-based VLAN segmentation
- Layer 2 security best practices
- Centralized network services
- Simplified management and scalability
- Enterprise-ready architecture suitable for a medium-sized hospital environment

---

# Related Documentation

This folder should be used together with the following project documentation:

- **Network Design Document (NDD)** – Complete design specifications and implementation details.
- **Site Acceptance Test (SAT)** – Verification and validation of all implemented technologies.
- **Operations & Maintenance Guide (OMG)** – Operational procedures, monitoring, maintenance, and troubleshooting guidance.

---

# Intended Audience

This documentation is intended for:

- Network Engineers
- Systems Administrators
- Infrastructure Engineers
- IT Support Professionals
- Technical Reviewers
- Recruiters and Hiring Managers

---

# Project Information

**Project:** Enterprise Hospital Network

**Author:** Ibrahim Iddris, CCNA

**Platform:** Cisco Packet Tracer

**Architecture:** Cisco Hierarchical Enterprise Network

**Routing Protocol:** OSPF

**Gateway Redundancy:** HSRP

**Repository Purpose:** Professional Networking Portfolio

---

The files in this folder provide the architectural blueprint for the Enterprise Hospital Network and serve as the foundation for the implementation, validation, and operational documentation included in this repository.