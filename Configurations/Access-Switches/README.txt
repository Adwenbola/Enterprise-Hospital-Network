# Access Switch Configurations

This folder contains the final running configurations for all Cisco Catalyst 2960 access switches deployed in the **Enterprise Hospital Network** project.

The access layer provides secure connectivity for end-user devices, including workstations, IP phones, printers, wireless access points, and departmental network devices. It also serves as the first line of defense against Layer 2 network attacks.

---

# Devices

- SW-ACC-GF-1
- SW-ACC-GF-2
- SW-ACC-FF-1
- SW-ACC-FF-2
- SW-ACC-SF-1
- SW-ACC-SF-2

These configurations represent the final validated configurations following successful completion of the Site Acceptance Test (SAT).

---

# Access Layer Responsibilities

The access switches provide:

- Secure connectivity for end devices
- VLAN-based network segmentation
- Voice VLAN support for IP phones
- Trunk connectivity to the redundant core switches
- Layer 2 security enforcement
- DHCP security
- ARP spoofing protection
- MAC address learning and access control

---

# Technologies Implemented

## VLAN Segmentation

Departmental VLANs were implemented to separate hospital services and improve network security and performance.

Configured VLANs include:

- VLAN 10 – Management
- VLAN 20 – Servers
- VLAN 30 – Voice
- VLAN 40 – CCTV
- VLAN 50 – Biomedical
- VLAN 60 – Staff Wi-Fi
- VLAN 70 – Guest Wi-Fi
- VLAN 80 – IoT / Clock
- VLAN 100 – Doctors
- VLAN 110 – Nurses
- VLAN 120 – Laboratory
- VLAN 130 – Pharmacy
- VLAN 140 – Finance
- VLAN 150 – Administration
- VLAN 160 – Radiology
- VLAN 170 – IT
- VLAN 999 – Native / Blackhole VLAN

---

## Trunking

- IEEE 802.1Q Trunk Links
- Native VLAN 999
- Restricted Allowed VLAN Lists
- Redundant Uplinks to Core Switches

---

## Layer 2 Security

The following security mechanisms were implemented:

- Port Security
- Sticky MAC Address Learning
- Maximum Secure MAC Addresses
- Restrict Violation Mode
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- PortFast
- BPDU Guard
- Native VLAN Hardening
- Shutdown of Unused Ports

---

## Network Services Support

The access switches support enterprise services including:

- DHCP Relay Traffic
- DNS Access
- NTP Synchronization
- Syslog Logging
- SNMP Monitoring
- TFTP Configuration Backup

---

# Site Acceptance Testing (SAT)

The following functions were successfully verified during testing:

- VLAN Membership Verification
- Trunk Link Verification
- CDP Neighbor Discovery
- Port Security Operation
- Sticky MAC Address Learning
- DHCP Snooping Bindings
- Dynamic ARP Inspection
- Inter-VLAN Connectivity
- Voice and Data VLAN Operation
- End Device Connectivity
- Secure Management Access
- NTP Synchronization
- Syslog Logging
- SNMP Monitoring
- Configuration Backup to TFTP

All validation tests completed successfully.

---

# Configuration Files

- SW-ACC-GF-1.txt
- SW-ACC-GF-2.txt
- SW-ACC-FF-1.txt
- SW-ACC-FF-2.txt
- SW-ACC-SF-1.txt
- SW-ACC-SF-2.txt

These files contain the final production-ready running configurations used in the Enterprise Hospital Network project.

---

# Project

**Enterprise Hospital Network**

Designed and implemented by **Ibrahim Iddris, CCNA**

This project demonstrates enterprise access layer design, VLAN segmentation, Layer 2 security, network hardening, and operational validation using Cisco Packet Tracer.
