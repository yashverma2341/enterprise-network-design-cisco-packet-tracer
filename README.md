# Enterprise Network Design & Implementation Using Cisco Packet Tracer

## Project Overview

This project demonstrates the design and implementation of a scalable, secure, and redundant enterprise network infrastructure using Cisco Packet Tracer.

The proposed network is designed for a corporate building accommodating approximately **600 employees across three floors**, with six separate departments and a dedicated server room.

The primary objective was to build a hierarchical network architecture that supports departmental segmentation, inter-department communication, secure network access, centralized IP address allocation, and redundant internet connectivity.

## Network Architecture

The network follows a hierarchical design incorporating:

- Two edge routers for WAN connectivity and redundancy.
- Two multilayer switches for Layer 3 routing and Layer 2 switching.
- Dual ISP connections for internet redundancy.
- Dedicated VLANs and subnets for each department.
- Wireless connectivity through departmental access points.
- A dedicated server room for centralized network services.

### Network Topology

<img width="823" height="635" alt="Screenshot 2026-11-27 at 9 05 01 PM" src="https://github.com/user-attachments/assets/f04aa143-1390-46ea-b63b-e949be39c0c2" />

## Business Requirements

| Floor | Department | Expected Devices/Users |
|---|---|---:|
| First Floor | Sales & Marketing | 120 |
| First Floor | HR & Logistics | 120 |
| Second Floor | Finance & Accounts | 120 |
| Second Floor | Administration & Public Relations | 120 |
| Third Floor | ICT | 120 |
| Third Floor | Server Room | 12 |

**Total expected capacity: 612 devices/users**, including the 12 server-room devices.

## VLAN and IP Addressing Plan

The network uses the 172.16.1.0-based addressing scheme, with separate subnets allocated to each department.

| VLAN | Department | Network Address | Subnet Mask |
|---|---|---|---|
| 10 | Sales & Marketing | 172.16.1.0/25 | 255.255.255.128 |
| 20 | HR & Logistics | 172.16.1.128/25 | 255.255.255.128 |
| 30 | Finance & Accounts | 172.16.2.0/25 | 255.255.255.128 |
| 40 | Administration & PR | 172.16.2.128/25 | 255.255.255.128 |
| 50 | ICT | 172.16.3.0/25 | 255.255.255.128 |
| 60 | Server Room | 172.16.3.128/28 | 255.255.255.240 |

The departmental /25 subnets provide 126 usable host addresses each, while the server-room /28 subnet provides 14 usable host addresses.

## Technologies Implemented

### 1. Network Design and Infrastructure
- Hierarchical network topology.
- Redundant routers and multilayer switches.
- Dual ISP connectivity.
- Appropriate network cabling and device interconnections.

### 2. Routing and Switching
- VLAN creation and port assignments.
- Inter-VLAN routing using Switch Virtual Interfaces (SVIs).
- OSPF dynamic routing.
- IP addressing and subnetting.
- Layer 2 and Layer 3 switching.

### 3. Network Services
- Dedicated DHCP server for dynamic IP allocation.
- Static IP addressing for server-room devices.
- Departmental wireless connectivity.
- DHCP relay configuration where required.

### 4. Network Security
- SSH configuration for secure remote device management.
- Standard and extended Access Control Lists (ACLs).
- Port security for Finance and Accounts.
- Sticky MAC address learning.
- Port-security violation mode: Shutdown.
- Basic device hardening.

### 5. Internet Connectivity
- Dual ISP WAN connectivity.
- Network Address Translation (NAT).
- Port Address Translation (PAT).
- ACL configuration for NAT traffic selection.
- OSPF route advertisement across the internal network.

## WAN Addressing

The design uses four public point-to-point WAN subnets:

| WAN Subnet | Prefix |
|---|---|
| ISP Link 1 | 195.136.17.0/30 |
| ISP Link 2 | 195.136.17.4/30 |
| ISP Link 3 | 195.136.17.8/30 |
| ISP Link 4 | 195.136.17.12/30 |

These links provide connectivity between the enterprise edge routers and the two ISP routers.

## Network Verification

The following checks form the network validation process:

- Verify VLAN creation and port assignments.
- Verify IP address allocation through DHCP.
- Verify communication between devices in different VLANs.
- Verify OSPF neighbor relationships and routing tables.
- Verify SSH remote access to routers and multilayer switches.
- Verify Finance department port-security behavior.
- Verify NAT/PAT translation and internet connectivity.
- Verify connectivity across the redundant network paths.

## Project Files

The repository is organized to contain the following resources:

```text
enterprise-network-design-cisco-packet-tracer/
│
├── README.md
│
├── Packet-Tracer/
│   └── enterprise-network-design.pkt
│
├── Screenshots/
│   ├── network-topology.png
│   ├── vlan-configuration.png
│   ├── ospf-verification.png
│   ├── dhcp-configuration.png
│   └── connectivity-testing.png
│
├── Configurations/
│   ├── router-configurations.txt
│   └── multilayer-switch-configurations.txt
│
└── Documentation/
    ├── ip-addressing-plan.md
    └── vlan-details.md
```

## Learning Outcomes

Through this project, I strengthened my practical understanding of:

- Enterprise network architecture and hierarchical design.
- VLAN segmentation and subnet planning.
- Routing and switching operations.
- OSPF dynamic routing.
- Redundant WAN connectivity.
- Network security and access control.
- DHCP, NAT, and PAT implementation.
- Network troubleshooting and connectivity verification.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Ethernet and wireless networking
- OSPF
- VLANs and SVIs
- DHCP, NAT/PAT and ACLs

---

**Project Type:** Practical Networking Lab

**Focus Areas:** Enterprise Networking | Routing & Switching | Network Security | Network Infrastructure

**Author:** Yash Verma

