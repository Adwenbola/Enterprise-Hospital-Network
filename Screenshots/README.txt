# Site Acceptance Test (SAT) Validation Screenshots

This folder contains the screenshots collected during the execution of the **Site Acceptance Test (SAT)** for the **Enterprise Hospital Network** project.

These screenshots provide visual evidence that the implemented network was successfully validated against the project requirements. Each screenshot corresponds to one or more test cases documented in the **Site Acceptance Test (SAT)** report.

---

# Purpose

The purpose of this folder is to provide supporting evidence for the successful implementation and verification of the Enterprise Hospital Network.

The screenshots demonstrate that the deployed infrastructure, network services, security features, redundancy mechanisms, and management protocols were tested and operated as expected.

---

# Validation Categories

## 1. Physical Infrastructure

Screenshots verifying:

- Device deployment
- Interface status
- Device connectivity
- CDP neighbor discovery

---

## 2. Layer 2 Validation

Screenshots verifying:

- VLAN creation
- VLAN membership
- 802.1Q trunk links
- Native VLAN 999
- Rapid PVST+
- Root bridge placement

---

## 3. Layer 3 Validation

Screenshots verifying:

- Inter-VLAN routing
- OSPF neighbor adjacencies
- Routing tables
- Default route propagation

---

## 4. High Availability

Screenshots verifying:

- HSRP Active/Standby status
- Gateway redundancy
- Successful HSRP failover testing

---

## 5. Enterprise Services

Screenshots verifying:

- DHCP address allocation
- DNS name resolution
- NAT/PAT translations
- SSH remote management
- NTP synchronization
- Syslog logging
- SNMP monitoring
- TFTP configuration backup

---

## 6. Network Security

Screenshots verifying:

- Port Security
- Sticky MAC Address learning
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Access Control validation

---

## 7. End-to-End Connectivity

Screenshots verifying:

- Inter-VLAN communication
- Internet connectivity
- Internal server reachability
- Guest network isolation
- Successful application and service testing

---

# Relationship to the SAT

Every screenshot contained in this folder corresponds to one or more validation tests documented in the **Site Acceptance Test (SAT)** report.

Together, the SAT document and these screenshots provide comprehensive evidence that the Enterprise Hospital Network satisfies the defined design and operational requirements.

---

# Screenshot Naming Convention

To simplify navigation, screenshots should use descriptive filenames.

Examples:

```
SAT-01_Interface_Status.png
SAT-02_CDP_Neighbors.png
SAT-03_VLAN_Verification.png
SAT-04_Trunk_Verification.png
SAT-05_Rapid_PVST.png
SAT-06_OSPF_Neighbors.png
SAT-07_Routing_Table.png
SAT-08_HSRP_Status.png
SAT-09_HSRP_Failover.png
SAT-10_DHCP_Verification.png
SAT-11_DNS_Verification.png
SAT-12_SSH_Verification.png
SAT-13_Port_Security.png
SAT-14_DHCP_Snooping.png
SAT-15_Dynamic_ARP_Inspection.png
SAT-16_NAT_PAT.png
SAT-17_NTP_Verification.png
SAT-18_Syslog_Verification.png
SAT-19_SNMP_Verification.png
SAT-20_TFTP_Backup.png
SAT-21_Internet_Connectivity.png
```

---

# Related Documentation

The screenshots in this folder complement the following project documentation:

- **Network Design Document (NDD)** – Explains the network architecture and design decisions.
- **Site Acceptance Test (SAT)** – Documents the verification process and references these screenshots as supporting evidence.
- **Operations & Maintenance Guide (OMG)** – Provides procedures for operating and maintaining the deployed network.

---

# Project Information

**Project:** Enterprise Hospital Network

**Author:** Ibrahim Iddris, CCNA

**Platform:** Cisco Packet Tracer

---

These screenshots serve as supporting evidence that the Enterprise Hospital Network was successfully implemented, verified, and validated according to enterprise networking best practices.
