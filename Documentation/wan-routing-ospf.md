# WAN Connectivity and OSPF Routing

## 1. Overview

The enterprise network implements a redundant Wide Area Network (WAN) architecture using two enterprise edge routers and two Internet Service Providers (ISPs).

Both enterprise routers are connected to both ISPs, providing multiple WAN connectivity paths.

Open Shortest Path First (OSPF) is implemented as the dynamic routing protocol to exchange routing information between the enterprise routers, multilayer switches, and ISP routers.

The design also incorporates static default routes, floating backup routes, and Port Address Translation (PAT) for external network connectivity.

## 2. WAN Architecture

The WAN infrastructure consists of:

- Two enterprise edge routers: CORE-R1 and CORE-R2.
- Two Internet Service Providers.
- Four point-to-point WAN connections.
- OSPF dynamic routing.
- Primary and backup static default routes.
- PAT for private-to-public address translation.

Each enterprise router has two serial interfaces connected to separate ISP connections.

This architecture provides alternative WAN paths and is intended to improve network availability.

## 3. WAN IP Addressing Plan

The following /30 subnets are configured for WAN connectivity.

| Connection | Enterprise Router IP | ISP Router IP | Network |
|---|---|---|---|
| CORE-R1 – ISP 1 | 195.136.17.1 | 195.136.17.2 | 195.136.17.0/30 |
| CORE-R1 – ISP 2 | 195.136.17.5 | 195.136.17.6 | 195.136.17.4/30 |
| CORE-R2 – ISP 1 | 195.136.17.9 | 195.136.17.10 | 195.136.17.8/30 |
| CORE-R2 – ISP 2 | 195.136.17.13 | 195.136.17.14 | 195.136.17.12/30 |

**Subnet Mask:** `255.255.255.252`

Each /30 subnet provides two usable host addresses, making it suitable for point-to-point WAN connections.

## 4. Internal Router-to-Multilayer Switch Connectivity

The enterprise routers are also connected to the internal multilayer switching infrastructure through dedicated /30 transit networks.

| Router | Interface | IP Address | Network |
|---|---|---|---|
| CORE-R1 | GigabitEthernet0/0 | 172.16.3.146/30 | 172.16.3.144/30 |
| CORE-R1 | GigabitEthernet0/1 | 172.16.3.154/30 | 172.16.3.152/30 |
| CORE-R2 | GigabitEthernet0/0 | 172.16.3.150/30 | 172.16.3.148/30 |
| CORE-R2 | GigabitEthernet0/1 | 172.16.3.158/30 | 172.16.3.156/30 |

These transit networks provide Layer 3 connectivity between the routers and multilayer switches and participate in OSPF routing.

## 5. OSPF Dynamic Routing

Open Shortest Path First (OSPF) is configured to provide dynamic route exchange between participating network devices.

The enterprise routers use OSPF process ID 10 and operate within Area 0.

### OSPF Configuration – CORE-R1

```cisco
router ospf 10
 router-id 4.4.4.4
 log-adjacency-changes
 network 172.16.3.144 0.0.0.3 area 0
 network 195.136.17.0 0.0.0.3 area 0
 network 195.136.17.4 0.0.0.3 area 0
 network 172.16.3.152 0.0.0.3 area 0
```

### OSPF Configuration – CORE-R2

```cisco
router ospf 10
 router-id 3.3.3.3
 log-adjacency-changes
 network 172.16.3.156 0.0.0.3 area 0
 network 195.136.17.8 0.0.0.3 area 0
 network 195.136.17.12 0.0.0.3 area 0
 network 172.16.3.148 0.0.0.3 area 0
```

### OSPF Implementation Benefits

- Dynamic exchange of routing information.
- Automatic calculation of preferred routing paths.
- Faster adaptation to supported topology changes.
- Improved routing scalability.
- Multiple available paths to internal networks.

## 6. OSPF Neighbor Verification

OSPF neighbor relationships were verified using:

```cisco
show ip ospf neighbor
```

The captured output shows four FULL OSPF adjacencies on each enterprise router.

| Neighbor Router ID | Device Role | Observed State |
|---|---|---|
| 1.1.1.1 | Multilayer switch | FULL |
| 2.2.2.2 | Multilayer switch | FULL |
| 5.5.5.5 | ISP router | FULL |
| 6.6.6.6 | ISP router | FULL |

The FULL state indicates that the OSPF neighbors successfully established adjacency and synchronized their link-state databases.

## 7. Routing Table Verification

Routing tables were inspected using:

```cisco
show ip route
```

The captured routing tables show that both enterprise routers learn the departmental VLAN networks through OSPF.

The following networks are present as OSPF routes:

| Network | Subnet |
|---|---|
| 172.16.1.0 | /25 |
| 172.16.1.128 | /25 |
| 172.16.2.0 | /25 |
| 172.16.2.128 | /25 |
| 172.16.3.0 | /25 |
| 172.16.3.128 | /28 |

The routing tables also show OSPF-learned routes to the remote WAN subnets.

Multiple next hops are visible for the internal departmental networks, demonstrating that alternative internal routing paths are available.

## 8. Static Default Routing and Backup Paths

Both enterprise routers use static default routes to direct traffic toward their ISP connections.

### CORE-R1

```cisco
ip route 0.0.0.0 0.0.0.0 Serial0/3/0
ip route 0.0.0.0 0.0.0.0 Serial0/3/1 70
```

### CORE-R2

```cisco
ip route 0.0.0.0 0.0.0.0 Serial0/3/0
ip route 0.0.0.0 0.0.0.0 Serial0/3/1 70
```

The first default route is the preferred route because it has the default administrative distance of 1.

The second route uses an administrative distance of 70, making it a floating static backup route.

If the preferred route is removed from the routing table, the backup route can become active, provided the backup path remains reachable.

## 9. Network Address Translation – PAT

Port Address Translation (PAT), also known as NAT overload, is configured on both enterprise routers.

PAT allows multiple internal devices using private IP addresses to share a public-facing interface address when communicating with external networks.

### CORE-R1 and CORE-R2 Configuration

```cisco
ip nat inside source list 1 interface Serial0/3/1 overload
```

Internal interfaces are configured with:

```cisco
ip nat inside
```

External serial interfaces are configured with:

```cisco
ip nat outside
```

The NAT access list permits the internal enterprise networks:

```cisco
access-list 1 permit 172.16.1.0 0.0.0.127
access-list 1 permit 172.16.1.128 0.0.0.127
access-list 1 permit 172.16.2.0 0.0.0.127
access-list 1 permit 172.16.2.128 0.0.0.127
access-list 1 permit 172.16.3.0 0.0.0.127
access-list 1 permit 172.16.3.128 0.0.0.15
```

These entries identify the internal subnets eligible for translation.

## 10. Verification Commands

The following commands are used to inspect WAN connectivity and routing behavior.

### Interface Status

```cisco
show ip interface brief
show interfaces
```

### Routing Table

```cisco
show ip route
```

### OSPF Status

```cisco
show ip ospf neighbor
show ip protocols
show ip ospf database
```

### NAT Verification

```cisco
show ip nat translations
show ip nat statistics
```

### Connectivity Testing

```cisco
ping <destination-ip>
traceroute <destination-ip>
```

## 11. Conclusion

The WAN implementation combines dual enterprise routers, dual ISP connectivity, OSPF dynamic routing, floating static default routes, and PAT.

OSPF provides dynamic route exchange between the participating devices, while the floating static routes provide an alternative default path when the preferred route is withdrawn.

Together, these configurations form a redundant WAN architecture designed to support enterprise connectivity, routing scalability, and external network access.
