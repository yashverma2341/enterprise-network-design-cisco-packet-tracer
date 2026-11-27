# Network Security Implementation

## 1. Overview

Security is an important component of the enterprise network design. Multiple security mechanisms are implemented to protect network devices, control traffic between departments, and restrict unauthorized access.

The network incorporates SSH for secure device management, port security for endpoint protection, Access Control Lists (ACLs) for traffic filtering, and Port Address Translation (PAT) for internet connectivity.

## 2. Secure Remote Management Using SSH

Secure Shell (SSH) is used to provide encrypted remote access to network devices.

Unlike Telnet, SSH encrypts management traffic, helping protect login credentials and administrative sessions from being exposed over the network.

**Security objectives:**
- Enable encrypted remote device management.
- Restrict administrative access to authorized users.
- Avoid insecure remote management through Telnet.

**Example Cisco IOS configuration:**

```cisco
hostname MLS-SW1
ip domain-name enterprise.local

username admin secret <ADMIN_PASSWORD>

crypto key generate rsa
1024

ip ssh version 2

line vty 0 4
 login local
 transport input ssh
```

*Note: This is an illustrative configuration. The hostname, domain name, username, RSA key size, and VTY range should match the actual device configuration.*

## 3. Port Security – Finance Department

Port security is implemented on the Finance department's switch access ports to restrict unauthorized devices from connecting to the network.

The configuration allows only one MAC address per protected port.

**Security features:**
- Maximum of one permitted MAC address per port.
- Sticky MAC learning to dynamically learn and retain the connected device's MAC address.
- Violation mode set to shutdown.
- Unauthorized devices trigger a port-security violation.

**Example Cisco IOS configuration:**

```cisco
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

This configuration is intended for Finance department access ports. The actual interface numbers depend on the switch port assignments.

## 4. Access Control Lists (ACLs)

Access Control Lists are used to control network traffic based on defined rules.

ACLs help restrict unauthorized communication and enforce traffic policies between different network segments.

**Security objectives:**
- Control communication between VLANs.
- Restrict access to sensitive network resources.
- Permit legitimate traffic required for business operations.
- Apply network access policies according to departmental requirements.

*The exact ACL rules, source and destination networks, and interface directions should be documented from the actual running configuration.*

## 5. Port Address Translation (PAT)

Port Address Translation (PAT), also known as NAT overload, allows multiple private IP addresses to share a public IP address when accessing external networks.

PAT translates internal private IP addresses into an externally routable address using different source port numbers to distinguish individual sessions.

**Security and networking benefits:**
- Allows multiple internal users to access the internet through a shared public IP.
- Conserves public IPv4 addresses.
- Hides internal private addressing from external networks.

*The actual NAT inside/outside interfaces, ACL, and overload address should be documented using the router configuration.*

## 6. Security Verification Commands

The following commands can be used to verify the security configuration.

### SSH Verification

```cisco
show ip ssh
show running-config
```

### Port Security Verification

```cisco
show port-security
show port-security interface FastEthernet0/1
show port-security address
```

### ACL Verification

```cisco
show access-lists
show ip interface
```

### NAT/PAT Verification

```cisco
show ip nat translations
show ip nat statistics
```

## 7. Conclusion

The security implementation adds multiple layers of protection to the enterprise network.

SSH provides secure administrative access, port security helps prevent unauthorized endpoint connections, ACLs enforce traffic restrictions, and PAT enables private network devices to access external networks.

Together, these mechanisms contribute to a more controlled and secure enterprise network environment.
