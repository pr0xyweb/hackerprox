# Exploring SNMPv1: What a Simple Network Enumeration Revealed

During my recent hands-on network security assessment, I explored the Simple Network Management Protocol (SNMP), focusing on SNMPv1 and the information that can be exposed through an improperly secured configuration.

I wanted to understand what an attacker or an unauthorized user might learn from an SNMP service when read access is available.

This exercise helped me understand why network management protocols deserve attention during security assessments.

## Understanding SNMP

SNMP (Simple Network Management Protocol) is commonly used by network administrators to monitor and manage devices such as routers, switches, servers, and other network equipment.

SNMP typically uses:

- UDP 161 for queries and responses
- UDP 162 for SNMP traps

One important security concern with SNMPv1 is that it does not provide encryption or strong authentication. Community strings are used to control access, and they are transmitted without encryption.

## My Testing Approach

I used Kali Linux and standard SNMP utilities to perform read-only enumeration.

My assessment focused on identifying the information returned by the SNMP service.

### 1. System Information Disclosure

I started by retrieving basic system information.

```bash
snmpwalk -v1 -c public TARGET_IP 1.3.6.1.2.1.1
```

The response revealed information such as:

- Device model
- RouterOS version
- System hostname
- System uptime

This information can help identify the device and understand its software environment.

### 2. Network Interface Enumeration

Next, I examined the network interface table.

```bash
snmpwalk -v1 -c public TARGET_IP 1.3.6.1.2.1.2.2
```

I was able to observe multiple network interfaces, including Ethernet interfaces, a bridge interface, and other interface details.

The output also contained interface descriptions, MAC addresses, operational status, and traffic counters.

This provided a better understanding of the device's network configuration.

### 3. IP Address Information

I then queried the IP address table.

```bash
snmpwalk -v1 -c public TARGET_IP 1.3.6.1.2.1.4.20
```

The response exposed configured IP addresses, interface associations, and subnet masks.

This information can help someone understand how different network interfaces are configured.

### 4. ARP Table Enumeration

One of the interesting parts of this assessment was examining the ARP table.

```bash
snmpwalk -v1 -c public TARGET_IP 1.3.6.1.2.1.4.22
```

The output contained IP-to-MAC address mappings for several network entries.

ARP information can provide insight into devices known to the router and the structure of its connected networks.

### 5. Routing Information

I also examined the routing table.

```bash
snmpwalk -v1 -c public TARGET_IP 1.3.6.1.2.1.4.24
```

The results exposed routing information, including destination networks, subnet masks, and next-hop addresses.

This was particularly useful for understanding how the device connects different network segments.

### 6. System Resources and Bridge Information

Finally, I reviewed additional SNMP information related to system resources and network bridging.

```bash
snmpwalk -v1 -c public TARGET_IP 1.3.6.1.2.1.25
```

The output included memory and storage information, while the bridge-related OIDs provided additional details about the network bridge configuration.

## What Did I Learn?

This assessment demonstrated how much infrastructure information can be exposed through SNMP read access.

The information I observed included:

- Device identification and software version
- Hostname and uptime
- Network interfaces and MAC addresses
- Configured IP addresses and subnet masks
- ARP table information
- Routing and network destination information
- Bridge configuration details
- Memory and storage information

Individually, some of these details may appear harmless. However, when combined, they can provide a useful picture of a network's architecture.

An attacker could potentially use this information during reconnaissance to better understand the infrastructure.

## Security Impact

If this level of SNMP access is available to unauthorized users, it may create an information disclosure risk.

The potential impact depends on factors such as network accessibility, community string configuration, exposed information, and the sensitivity of the infrastructure.

SNMPv1 should not be exposed unnecessarily, especially to untrusted networks.

## Recommendations

To improve SNMP security:

1. Disable SNMPv1 and SNMPv2c where they are not required.
2. Prefer SNMPv3 with authentication and encryption.
3. Restrict UDP port 161 to trusted management systems.
4. Avoid default community strings.
5. Apply read-only permissions and least-privilege access.
6. Monitor and review SNMP access.

## Final Thoughts

This was a valuable practical learning experience for me.

It helped me understand how a network service that is often overlooked can reveal useful information about an organization's infrastructure.

I also learned an important lesson in vulnerability assessment: finding exposed information is only the first step. Understanding the actual security impact, validating unauthorized access, collecting clear evidence, and writing a meaningful report are equally important.

**Tools Used:** Kali Linux, Nmap, Net-SNMP (`snmpwalk`, `snmpget`)

**Focus Areas:** Network Enumeration | SNMP Security | Information Disclosure | Network Reconnaissance

#CyberSecurity #NetworkSecurity #SNMP #KaliLinux #PenetrationTesting #InformationDisclosure #BugBounty #EthicalHacking
