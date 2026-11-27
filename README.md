# Enterprise Network Design & Implementation Using Cisco Packet Tracer

A practical enterprise networking project demonstrating hierarchical network architecture, VLAN segmentation, inter-VLAN routing, OSPF, dual-ISP connectivity, DHCP, NAT/PAT, and network security using Cisco Packet Tracer.

<p align="center">
  <img src="Screenshots/Topology.png" alt="Enterprise Network Topology" width="850">
</p>

## 1. Project Overview

This project focuses on designing and implementing an enterprise network infrastructure for an organization with approximately 600 users distributed across three floors, six departments, and a dedicated server room.

The network is designed to provide:

- Department-wise network segmentation.
- Centralized IP address allocation through DHCP.
- Inter-VLAN communication using Layer 3 switching.
- Dynamic routing using OSPF.
- Redundant WAN connectivity through two ISP connections per enterprise router.
- Secure remote device management using SSH.
- Network address translation using PAT.
- Access-port security for the Finance department.

The implementation was developed and tested in Cisco Packet Tracer.

## 2. Business Requirements

The proposed infrastructure accommodates the following departments:

| Floor | Department | Planned Capacity |
|---|---|---:|
| First Floor | Sales & Marketing | 120 |
| First Floor | HR & Logistics | 120 |
| Second Floor | Finance & Accounts | 120 |
| Second Floor | Administration & Public Relations | 120 |
| Third Floor | ICT | 120 |
| Third Floor | Server Room | 12 |
| **Total** | | **612** |

The five departmental networks are planned for approximately 120 users each. The server room has a separate allocation for 12 devices.

## 3. Network Architecture

The network follows a hierarchical design with redundant routing and switching components.

### Core infrastructure

| Component | Quantity | Purpose |
|---|---:|---|
| Enterprise edge routers | 2 | WAN connectivity and routing |
| Multilayer switches | 2 | Inter-VLAN routing and Layer 3 connectivity |
| ISP routers | 2 | External WAN connectivity |
| Departmental access switches | As deployed | End-device connectivity |
| Wireless access points | As deployed | Departmental wireless access |
| Server infrastructure | 12 planned devices | Centralized network services |

### Architecture highlights

- Two enterprise routers: CORE-R1 and CORE-R2.
- Two multilayer switches providing Layer 3 connectivity.
- Two ISP routers.
- Four point-to-point WAN links.
- Dedicated VLANs for departments and the server room.
- Centralized DHCP and DNS services.
- Dedicated router-to-switch transit networks.

## 4. VLAN and IP Addressing Plan

The internal network uses the private address space beginning at `172.16.1.0`.

Each department has a dedicated VLAN and subnet.

| VLAN | Department | Network | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | Sales & Marketing | 172.16.1.0/25 | 255.255.255.128 | 172.16.1.1 |
| 20 | HR & Logistics | 172.16.1.128/25 | 255.255.255.128 | 172.16.1.129 |
| 30 | Finance & Accounts | 172.16.2.0/25 | 255.255.255.128 | 172.16.2.1 |
| 40 | Administration & PR | 172.16.2.128/25 | 255.255.255.128 | 172.16.2.129 |
| 50 | ICT | 172.16.3.0/25 | 255.255.255.128 | 172.16.3.1 |
| 60 | Server Room | 172.16.3.128/28 | 255.255.255.240 | 172.16.3.129 |

### Addressing strategy

- Departmental VLANs use `/25` subnets, providing 126 usable host addresses each.
- The server room uses a `/28` subnet, providing 14 usable host addresses.
- Departmental clients obtain their addresses dynamically through DHCP.
- Server-room devices use static IP addressing.
- The DHCP server is configured at `172.16.3.130`.
- The DNS server is configured at `172.16.3.131`.

## 5. Technologies and Implementation

### 5.1 VLAN Segmentation

Separate VLANs are configured for each department and the server room.

This provides logical separation of departmental traffic and makes network administration easier.

### 5.2 Inter-VLAN Routing

Inter-VLAN routing is implemented using Switch Virtual Interfaces (SVIs) on the multilayer switching infrastructure.

The SVIs provide default gateways for the departmental VLANs.

DHCP relay is configured using `ip helper-address` to forward client DHCP requests to the centralized DHCP server.

### 5.3 OSPF Dynamic Routing

OSPF process ID 10 is configured on the enterprise routers.

The supplied router configurations use:

| Router | OSPF Router ID | Area |
|---|---|---|
| CORE-R1 | 4.4.4.4 | 0 |
| CORE-R2 | 3.3.3.3 | 0 |

OSPF is used to exchange routing information across the enterprise routing infrastructure and participating ISP routers.

The supplied `show ip ospf neighbor` outputs showed four FULL adjacencies on each enterprise router.

The routing tables also showed OSPF-learned departmental networks with multiple next hops, demonstrating equal-cost routing paths.

### 5.4 WAN Connectivity and Redundancy

Both enterprise routers have connections to both ISP routers.

The WAN links use the following point-to-point networks:

| WAN Network | Prefix |
|---|---|
| CORE-R1 – ISP 1 | 195.136.17.0/30 |
| CORE-R1 – ISP 2 | 195.136.17.4/30 |
| CORE-R2 – ISP 1 | 195.136.17.8/30 |
| CORE-R2 – ISP 2 | 195.136.17.12/30 |

The routers are configured with:

- A preferred static default route.
- A floating static backup default route with administrative distance 70.

**Redundancy note:** The configurations demonstrate primary and backup route definitions. End-to-end automatic ISP failover has not yet been established through documented failure testing or IP SLA tracking.

### 5.5 DHCP and Network Services

A centralized DHCP server is configured to allocate addresses to departmental clients.

The multilayer switch SVIs use DHCP relay to forward requests to the server at `172.16.3.130`.

The server room also contains a separately configured DNS server at `172.16.3.131`.

### 5.6 Network Security

The project includes several security-related configurations.

**SSH remote management**
- SSH version 2 is configured on CORE-R1 and CORE-R2.
- Local username authentication is configured.
- VTY access is configured to accept SSH rather than Telnet.

**Finance switch port security**
- Sticky MAC address configuration is present on Finance access interfaces.
- Port security is explicitly enabled on FastEthernet0/5 in the supplied configuration.
- The supplied configuration does not establish that `maximum 1` and `violation shutdown` are configured across all Finance access ports.

**Access Control Lists**
- Standard ACL 1 is configured on both core routers.
- It identifies internal enterprise networks eligible for NAT translation.
- It should not be interpreted as proof of departmental traffic restrictions.

### 5.7 NAT and PAT

PAT is configured on both enterprise routers to translate eligible internal source addresses using an external interface address.

The configuration references standard ACL 1 for internal network selection.

**Configuration observation:** Both routers reference Serial0/3/1 for PAT overload, while their preferred static default route points to Serial0/3/0. This requires further validation to ensure that NAT operates correctly over the preferred and backup ISP paths.

## 6. Network Verification and Evidence

The repository includes screenshots documenting different aspects of the implementation.

| Evidence | Screenshot |
|---|---|
| Complete network topology | [Topology.png](Screenshots/Topology.png) |
| DHCP client configuration | [DHCP for PC.png](Screenshots/DHCP%20for%20PC.png) |
| NAT translations | [NAT Translations.png](Screenshots/NAT%20Translations.png) |
| OSPF neighbor verification | [OSPF verification.png](Screenshots/OSPF%20verification.png) |
| Connectivity testing | [Ping Test.png](Screenshots/Ping%20Test.png) |
| Finance port security | [Port Security.png](Screenshots/Port%20Security.png) |
| Routing table | [Routes.png](Screenshots/Routes.png) |

### Useful Cisco IOS verification commands

**VLANs and interfaces**
```cisco
show vlan brief
show ip interface brief
show interfaces trunk
```

**Routing and OSPF**
```cisco
show ip route
show ip ospf neighbor
show ip route ospf
show ip protocols
```

**DHCP**
```cisco
show ip dhcp binding
show ip dhcp pool
```

**NAT/PAT**
```cisco
show ip nat translations
show ip nat statistics
```

**Port security**
```cisco
show port-security
show port-security address
show port-security interface FastEthernet0/5
```

**Connectivity**
```cisco
ping <destination-ip>
traceroute <destination-ip>
```

Actual test outcomes should be recorded separately from configuration evidence. The presence of a screenshot does not, by itself, establish that every feature or failover scenario has passed testing.

## 7. Repository Structure

```text
enterprise-network-design-cisco-packet-tracer/
│
├── README.md
│
├── Company Network infrastructure.pkt
│
├── Documentation/
│   ├── ip-addressing-plan.md
│   ├── vlan-details.md
│   ├── wan-routing-ospf.md
│   └── security-implementation.md
│
└── Screenshots/
    ├── Topology.png
    ├── DHCP for PC.png
    ├── NAT Translations.png
    ├── OSPF verification.png
    ├── Ping Test.png
    ├── Port Security.png
    ├── Routes.png
    └── .gitkeep
```

## 8. Project Documentation

Detailed implementation notes are available in the following documents:

| Document | Description |
|---|---|
| [IP Addressing Plan](Documentation/ip-addressing-plan.md) | Subnet allocation and IP addressing |
| [VLAN Details](Documentation/vlan-details.md) | VLAN configuration and inter-VLAN routing |
| [WAN Routing & OSPF](Documentation/wan-routing-ospf.md) | WAN addressing, OSPF, routing and PAT |
| [Security Implementation](Documentation/security-implementation.md) | SSH, port security, ACLs and security observations |

## 9. Key Learning Outcomes

This project provided practical experience with:

- Designing hierarchical enterprise network architectures.
- Planning IPv4 subnets and VLAN allocation.
- Configuring Layer 2 switching and Layer 3 routing.
- Implementing inter-VLAN routing using SVIs.
- Configuring centralized DHCP and DHCP relay.
- Implementing OSPF dynamic routing and understanding neighbor relationships.
- Designing redundant WAN connectivity.
- Configuring NAT/PAT and understanding ACL-based address selection.
- Implementing SSH-based network device management.
- Applying switch port-security concepts.
- Troubleshooting routing, connectivity and network services.

## 10. Tools and Technologies

| Category | Technology |
|---|---|
| Network simulation | Cisco Packet Tracer |
| Routing | OSPF, Static Routing |
| Switching | VLANs, SVIs, Layer 2/Layer 3 Switching |
| Network services | DHCP, DNS |
| Network security | SSH, ACLs, Port Security |
| Address translation | NAT, PAT |
| Addressing | IPv4, CIDR, VLSM |

## 11. Project Files

**Cisco Packet Tracer simulation:**

[Download / View Company Network infrastructure.pkt](Company%20Network%20infrastructure.pkt)

The Packet Tracer file contains the network simulation and can be opened using Cisco Packet Tracer.

---

**Project Type:** Enterprise Networking Lab

**Focus Areas:** Network Infrastructure | Routing & Switching | Enterprise Networking | Network Security

**Author:** Yash Verma
