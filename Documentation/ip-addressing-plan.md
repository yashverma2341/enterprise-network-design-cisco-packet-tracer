# IP Addressing and Subnetting Plan

## 1. Overview

This document outlines the IPv4 addressing scheme implemented for the enterprise network using the private address space `172.16.1.0` as the base network.

The network is segmented into separate subnets for each department to provide logical separation, efficient IP allocation, and simplified network management.

A `/25` subnet mask is allocated to each department with approximately 120 expected users. The server room uses a `/28` subnet for its 12 devices.

## 2. Departmental IP Address Allocation

| VLAN | Department | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | Sales & Marketing | 172.16.1.0/25 | 255.255.255.128 | 172.16.1.1 |
| 20 | HR & Logistics | 172.16.1.128/25 | 255.255.255.128 | 172.16.1.129 |
| 30 | Finance & Accounts | 172.16.2.0/25 | 255.255.255.128 | 172.16.2.1 |
| 40 | Administration & Public Relations | 172.16.2.128/25 | 255.255.255.128 | 172.16.2.129 |
| 50 | ICT | 172.16.3.0/25 | 255.255.255.128 | 172.16.3.1 |
| 60 | Server Room | 172.16.3.128/28 | 255.255.255.240 | 172.16.3.129 |

## 3. DHCP Configuration

A dedicated DHCP server is configured in the server room to provide dynamic IPv4 address allocation to departmental devices.

The following DHCP pool configurations were implemented:

| Department | DHCP Start IP | Default Gateway |
|---|---|---|
| Sales & Marketing | 172.16.1.6 | 172.16.1.1 |
| HR & Logistics | 172.16.1.134 | 172.16.1.129 |
| Finance & Accounts | 172.16.2.6 | 172.16.2.1 |
| Administration & PR | 172.16.2.134 | 172.16.2.129 |
| ICT | 172.16.3.6 | 172.16.3.1 |

### DHCP Design Considerations

- Each department has a separate DHCP address pool.
- Default gateways are configured according to the respective departmental subnet.
- Lower IP addresses are left available for infrastructure and statically assigned devices.
- DHCP relay functionality is required on the departmental Layer 3 interfaces where the DHCP server is located in a different subnet.

## 4. Server Room Addressing

The server room uses a dedicated `/28` subnet.

| Parameter | Configuration |
|---|---|
| Network Address | 172.16.3.128 |
| Subnet Mask | 255.255.255.240 |
| Default Gateway | 172.16.3.129 |
| First Usable IP | 172.16.3.129 |
| Last Usable IP | 172.16.3.142 |
| Broadcast Address | 172.16.3.143 |
| DNS Server | 172.16.3.131 |
| Address Allocation | Static |

All server-room devices are assigned static IP addresses to maintain consistent network addressing.

## 5. Subnetting Summary

| Subnet | Usable Host Range | Broadcast Address | Usable Hosts |
|---|---|---|---:|
| 172.16.1.0/25 | 172.16.1.1 – 172.16.1.126 | 172.16.1.127 | 126 |
| 172.16.1.128/25 | 172.16.1.129 – 172.16.1.254 | 172.16.1.255 | 126 |
| 172.16.2.0/25 | 172.16.2.1 – 172.16.2.126 | 172.16.2.127 | 126 |
| 172.16.2.128/25 | 172.16.2.129 – 172.16.2.254 | 172.16.2.255 | 126 |
| 172.16.3.0/25 | 172.16.3.1 – 172.16.3.126 | 172.16.3.127 | 126 |
| 172.16.3.128/28 | 172.16.3.129 – 172.16.3.142 | 172.16.3.143
