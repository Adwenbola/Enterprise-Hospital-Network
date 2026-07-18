# Enterprise Hospital Network Documentation

This folder contains the primary technical documentation for the **Enterprise Hospital Network** project. These documents collectively describe the network design, validate the implementation, and provide operational procedures for maintaining the environment.

---

# Documentation Overview

**Network Design Document (NDD)** | Describes the architecture, design decisions, IP addressing, VLANs, routing, redundancy, security, and enterprise services implemented in the network. |

**Site Acceptance Test (SAT)** | Documents the verification and validation process used to confirm that every network component and service operates according to the project requirements. |

**Operations & Maintenance Guide (OMG)** | Provides operational procedures, maintenance schedules, monitoring guidelines, backup procedures, troubleshooting workflows, and best practices for maintaining the network after deployment. |

---

# Network Design Document (NDD)

The Network Design Document provides the complete technical blueprint of the Enterprise Hospital Network.

It includes:

- Executive Summary
- Project Scope
- Enterprise Network Architecture
- Device Inventory
- IP Addressing Plan
- VLAN Design
- Layer 2 Design
- Layer 3 Design
- OSPF Routing
- HSRP Redundancy
- Enterprise Services
- Security Design
- Internet Connectivity
- Design Decisions
- Validation Summary
- Lessons Learned
- Future Enhancements

This document explains **why the network was designed the way it was**.

---

# Site Acceptance Test (SAT)

The Site Acceptance Test validates that the implemented network satisfies all functional and technical requirements.

The SAT includes:

- Physical Infrastructure Verification
- Interface Verification
- CDP Neighbor Discovery
- VLAN Validation
- Trunk Verification
- Rapid PVST+ Verification
- OSPF Validation
- Routing Verification
- HSRP Verification
- HSRP Failover Testing
- DHCP Verification
- DNS Verification
- SSH Verification
- Port Security Validation
- DHCP Snooping Verification
- Dynamic ARP Inspection Validation
- NAT/PAT Verification
- Syslog Verification
- NTP Verification
- SNMP Verification
- TFTP Backup Verification
- Internet Connectivity Testing

Each test contains:

- Test Objective
- Verification Commands
- Expected Result
- Actual Result
- Pass / Fail Status
- Supporting Evidence

This document proves **that the network functions as designed**.

---

# Operations & Maintenance Guide (OMG)

The Operations & Maintenance Guide provides procedures required to operate and maintain the network after deployment.

Topics include:

- Daily Operations
- Weekly Maintenance
- Monthly Maintenance
- Configuration Backup & Restore
- Network Monitoring
- NTP Operations
- Syslog Monitoring
- SNMP Monitoring
- DHCP Management
- DNS Verification
- HSRP Operations
- NAT/PAT Monitoring
- Layer 2 Security Operations
- Troubleshooting Procedures
- Change Management
- Preventive Maintenance
- Best Practices

This document explains **how the network should be operated and maintained**.

---

# Document Relationship

The three documents complement each other throughout the network lifecycle:

```
          Network Design Document
                    │
                    ▼
        Network Implementation
                    │
                    ▼
       Site Acceptance Testing
                    │
                    ▼
    Operations & Maintenance Guide
```

- **Network Design Document** explains the design.
- **Site Acceptance Test** validates the implementation.
- **Operations & Maintenance Guide** supports long-term operation and maintenance.

---

# Intended Audience

This documentation is suitable for:

- Network Engineers
- Systems Administrators
- Infrastructure Engineers
- IT Support Teams
- Technical Reviewers
- Hiring Managers
- Recruiters evaluating practical networking skills

---

# Technologies Covered

- Cisco Catalyst 3560
- Cisco Catalyst 2960
- Cisco 2911 Routers
- VLAN Segmentation
- Rapid PVST+
- Inter-VLAN Routing
- OSPF
- HSRP
- NAT/PAT
- DHCP
- DNS
- SSH
- Syslog
- SNMP
- NTP
- TFTP
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)

---

# Project Information

**Project:** Enterprise Hospital Network

**Author:** Ibrahim Iddris, CCNA

**Platform:** Cisco Packet Tracer

**Documentation Version:** 1.0

---

This documentation demonstrates enterprise networking best practices for designing, implementing, validating, and operating a secure, resilient, and highly available hospital network.