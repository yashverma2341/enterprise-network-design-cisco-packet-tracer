# Network Security Implementation

## 1. Overview

Security is an important component of the enterprise network design. Multiple security mechanisms are implemented to protect network devices, control access, and restrict unauthorized connections.

The Finance department switch includes port-security configurations, sticky MAC address learning, password encryption, and a login warning banner.

Additional security mechanisms include SSH for secure remote management, ACLs for traffic filtering, and PAT for internet connectivity, subject to their respective device configurations.

## 2. Finance Department – Port Security

Port security is configured on the Finance department switch (`Finance-SW`) to help control which devices can connect to designated access ports.

The Finance department is assigned to VLAN 30.

### Configuration Details

- Switch hostname: `Finance-SW`
- Department VLAN: VLAN 30
- Access interfaces: FastEthernet0/3–FastEthernet0/24
- Sticky MAC learning commands: Configured on FastEthernet0/3–FastEthernet0/24
- Explicit port-security enablement: FastEthernet0/5
- Statically recorded sticky MAC address on FastEthernet0/5: `0001.6385.C844`

### Configuration Example – FastEthernet0/5

```cisco
interface FastEthernet0/5
 switchport access vlan 30
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 0001.6385.C844
```

Sticky MAC learning allows the switch to learn and retain MAC addresses associated with an interface.

The explicitly configured port-security feature on FastEthernet0/5 helps restrict unauthorized device connections based on the permitted MAC address.

**Note:** The supplied configuration explicitly enables port security only on FastEthernet0/5. Other Finance access ports have sticky MAC commands, but do not explicitly show `switchport port-security`.

## 3. Password Encryption

The Finance switch has the following global configuration:

```cisco
service password-encryption
```

This command encrypts or obfuscates supported plaintext passwords in the device configuration.

It provides basic protection against casual viewing of passwords in configuration output. Cisco Type 7 encryption is reversible and should not be considered strong password security.

## 4. Login Warning Banner

A Message of the Day (MOTD) banner is configured to warn unauthorized users before accessing the switch.

```cisco
banner motd ^CNO Unauthorised Access!!^C
```

This displays an access warning when users connect to the device.

## 5. Console and Remote Access Authentication

Console login authentication is configured using:

```cisco
line con 0
 password 7 <REDACTED>
 login
```

VTY lines are configured with login authentication:

```cisco
line vty 0 4
 login

line vty 5 15
 login
```

The supplied configuration does not show a VTY password or local username configuration. SSH is also not demonstrated by this configuration.

## 6. VLAN 1 Shutdown

The default VLAN 1 SVI is administratively disabled:

```cisco
interface Vlan1
 no ip address
 shutdown
```

This prevents the VLAN 1 SVI from operating as an active Layer 3 interface on this switch.

## 7. Verification Commands

The following commands can be used to inspect the security configuration:

```cisco
show running-config
show port-security
show port-security interface FastEthernet0/5
show port-security address
show vlan brief
```

## 8. Conclusion

The Finance department switch incorporates basic network security measures, including sticky MAC address configuration, explicitly enabled port security on FastEthernet0/5, password encryption, console authentication, and an unauthorized-access warning banner.

These configurations contribute to improved access control and network administration within the Finance department.

Further security enhancements can include consistent port-security enforcement across all Finance access ports, appropriate violation settings, and secure SSH-based remote management.
