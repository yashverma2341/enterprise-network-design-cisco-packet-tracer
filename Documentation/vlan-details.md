# VLAN Details and Configuration

## 1. Overview

The enterprise network uses Virtual Local Area Networks (VLANs) to logically separate departments and improve network management, security, and performance.

A total of six VLANs have been configured to segment the network based on departmental requirements. Each VLAN has a dedicated IP subnet and default gateway configured through Switched Virtual Interfaces (SVIs) on the multilayer switch.

The network also uses centralized DHCP services to dynamically assign IP addresses to client devices across different VLANs.

## 2. VLAN Allocation and IP Addressing

| VLAN ID | Department | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | Sales & Marketing | 172.16.1.0/25 | 255.255.255.128 | 172.16.1.1 |
| 20 | HR & Logistics | 172.16.1.128/25 | 255.255.255.128 | 172.16.1.129 |
| 30 | Finance & Accounts | 172.16.2.0/25 | 255.255.255.128 | 172.16.2.1 |
| 40 | Administration & PR | 172.16.2.128/25 | 255.255.255.128 | 172.16.2.129 |
| 50 | ICT | 172.16.3.0/25 | 255.255.255.128 | 172.16.3.1 |
| 60 | Server Room | 172.16.3.128/28 | 255.255.255.240 | 172.16.3.129 |

## 3. DHCP Address Allocation

A centralized DHCP server is configured to distribute IP addresses automatically to client devices across the departmental VLANs.

**DHCP Server IP:** `172.16.3.130`

**DNS Server IP:** `172.16.3.131`

The DHCP starting addresses are configured as follows:

| VLAN | Department | DHCP Starting IP | Default Gateway |
|---|---|---|---|
| 10 | Sales & Marketing | 172.16.1.6 | 172.16.1.1 |
| 20 | HR & Logistics | 172.16.1.134 | 172.16.1.129 |
| 30 | Finance & Accounts | 172.16.2.6 | 172.16.2.1 |
| 40 | Administration & PR | 172.16.2.134 | 172.16.2.129 |
| 50 | ICT | 172.16.3.6 | 172.16.3.1 |

The server-room devices in VLAN 60 use static IP addressing.

## 4. Inter-VLAN Routing

Inter-VLAN routing is implemented using Switched Virtual Interfaces (SVIs) on the multilayer switch.

Each SVI acts as the default gateway for its respective VLAN, allowing communication between different VLANs through Layer 3 switching.

### SVI Configuration

```cisco
interface Vlan10
 mac-address 00d0.bae6.3501
 ip address 172.16.1.1 255.255.255.128
 ip helper-address 172.16.3.130

interface Vlan20
 mac-address 00d0.bae6.3502
 ip address 172.16.1.129 255.255.255.128
 ip helper-address 172.16.3.130

interface Vlan30
 mac-address 00d0.bae6.3503
 ip address 172.16.2.1 255.255.255.128
 ip helper-address 172.16.3.130

interface Vlan40
 mac-address 00d0.bae6.3504
 ip address 172.16.2.129 255.255.255.128
 ip helper-address 172.16.3.130

interface Vlan50
 mac-address 00d0.bae6.3505
 ip address 172.16.3.1 255.255.255.128
 ip helper-address 172.16.3.130

interface Vlan60
 mac-address 00d0.bae6.3506
 ip address 172.16.3.129 255.255.255.240
 ip helper-address 172.16.3.130
```

## 5. DHCP Relay Configuration

The `ip helper-address` command is configured on the departmental SVIs to enable DHCP relay functionality.

DHCP clients initially send DHCP Discover messages as broadcasts. Since routers do not normally forward these broadcasts between different subnets, the multilayer switch forwards the DHCP requests to the centralized DHCP server.

**DHCP Relay Destination:** `172.16.3.130`

This allows clients in different VLANs to obtain IP addresses from a single centralized DHCP server without requiring an individual DHCP server in every VLAN.

The DHCP server is located in VLAN 60. Since it is directly connected to that subnet, DHCP relay is not normally required on VLAN 60 itself.

## 6. VLAN Segmentation Benefits

The VLAN-based design provides the following benefits:

- **Network Segmentation:** Separates departmental traffic into logical networks.
- **Improved Security:** Helps restrict unnecessary communication between departments when combined with ACLs.
- **Better Network Management:** Makes it easier to manage IP addressing and network policies.
- **Reduced Broadcast Domains:** Limits broadcast traffic within individual VLANs.
- **Centralized DHCP:** Simplifies IP address allocation across multiple departments.
- **Scalability:** Allows additional users and devices to be accommodated within the allocated subnets.

## 7. Verification Commands

The following Cisco IOS commands can be used to verify VLANs, SVI status, and Layer 3 routing.

```cisco
show vlan brief
show ip interface brief
show ip route
show running-config
show interfaces trunk
```

To verify Layer 3 routing, check that IP routing is enabled:

```cisco
ip routing
```

## 8. Conclusion

The VLAN implementation provides a structured and scalable network architecture for the enterprise environment. By separating departments into individual VLANs, configuring dedicated gateway interfaces, and implementing centralized DHCP relay, the network supports efficient communication and simplified administration.

Additional security controls, including ACLs and Finance department port security, complement the VLAN segmentation strategy.
