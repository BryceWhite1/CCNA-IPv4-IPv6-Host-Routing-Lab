# CCNA Lab 03 — IPv4 & IPv6 Static Host Routing

## Project Overview

This hands-on Cisco Packet Tracer lab demonstrates the configuration, verification, and troubleshooting of IPv4 and IPv6 static host routes in a dual-stack network environment.

**CCNA 200-301 v1.1 | Domain 3.3 — IP Connectivity**

## Lab Objectives

- Configure IPv4 and IPv6 addressing.
- Configure IPv4 /32 static host routes.
- Configure IPv6 /128 static host routes.
- Enable IPv6 packet forwarding.
- Interpret IPv4 and IPv6 routing tables.
- Verify bidirectional network connectivity.
- Demonstrate destination-specific route matching.
- Identify and resolve network configuration errors.

## Network Topology

![Network Topology](screenshots/01_Network_Topology.png)

PC1 --- R1 --- R2 --- PC2

### Equipment and Tools

- Cisco Packet Tracer
- Two Cisco 1941 routers
- Two end-user PCs
- Cisco IOS CLI

## IP Addressing Table

| Device | Interface | IPv4 Address | IPv6 Address |
|---|---|---|---|
| PC1 | FastEthernet0 | 192.168.1.10/24 | 2001:DB8:1::10/64 |
| R1 | G0/0 | 192.168.1.1/24 | 2001:DB8:1::1/64 |
| R1 | G0/1 | 10.0.0.1/30 | 2001:DB8:12::1/64 |
| R2 | G0/1 | 10.0.0.2/30 | 2001:DB8:12::2/64 |
| R2 | G0/0 | 192.168.2.1/24 | 2001:DB8:2::1/64 |
| PC2 | FastEthernet0 | 192.168.2.10/24 | 2001:DB8:2::10/64 |

## Static Host Route Configuration

### Router 1

```cisco
ipv6 unicast-routing
ip route 192.168.2.10 255.255.255.255 10.0.0.2
ipv6 route 2001:DB8:2::10/128 2001:DB8:12::2
```

### Router 2

```cisco
ipv6 unicast-routing
ip route 192.168.1.10 255.255.255.255 10.0.0.1
ipv6 route 2001:DB8:1::10/128 2001:DB8:12::1
```

## Routing Table Verification

### R1 IPv4 Routing Table

![R1 IPv4 Routing Table](screenshots/04_R1_IPv4_Routing_Table.png)

### R2 IPv4 Routing Table

![R2 IPv4 Routing Table](screenshots/05_R2_IPv4_Routing_Table.png)

### R1 IPv6 Routing Table

![R1 IPv6 Routing Table](screenshots/06_R1_IPv6_Routing_Table.png)

### R2 IPv6 Routing Table

![R2 IPv6 Routing Table](screenshots/07_R2_IPv6_Routing_Table.png)

## Connectivity Testing

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| IPv4 PC1 to PC2 | Success | Success | PASS |
| IPv4 PC2 to PC1 | Success | Success | PASS |
| IPv6 PC1 to PC2 | Success | Success | PASS |
| IPv6 PC2 to PC1 | Success | Success | PASS |
| IPv4 unmatched destination | Failure | Failure | PASS |
| IPv6 unmatched destination | Failure | Failure | PASS |

**Final validation: 6/6 tests passed.**

### Successful IPv4 Connectivity

![IPv4 Ping](screenshots/08_IPv4_Successful_Ping.png)

### Successful IPv6 Connectivity

![IPv6 Ping](screenshots/09_IPv6_Successful_Ping.png)

### IPv4 Unmatched Destination

![IPv4 Unmatched Destination](screenshots/10_IPv4_Unmatched_Destination.png)

### IPv6 Unmatched Destination

![IPv6 Unmatched Destination](screenshots/11_IPv6_Unmatched_Destination.png)

The unsuccessful ping tests demonstrate that host routes match individual destination addresses rather than entire remote networks. Without another matching route or a default route, the router cannot forward traffic to unmatched destinations.

## Troubleshooting Case Study

### Problem

IPv4 end-to-end connectivity was successful, but IPv6 communication between PC1 and PC2 initially failed.

### Troubleshooting Methodology

1. Verified IPv6 connectivity between PC1 and R1.
2. Verified IPv6 connectivity between R1 and R2.
3. Verified IPv6 connectivity between PC2 and R2.
4. Confirmed IPv6 static host routes on both routers.
5. Verified IPv6 unicast routing was enabled.
6. Inspected end-device IPv6 configurations.

### Root Cause

PC1's IPv6 default gateway was incorrectly configured with its own IPv6 address instead of R1's LAN interface address.

### Resolution

Incorrect gateway:
2001:DB8:1::10

Correct gateway:
2001:DB8:1::1

After correcting the default gateway, bidirectional IPv6 connectivity was successfully established.

### Key Takeaway

Successful local connectivity does not guarantee successful communication with remote networks. A systematic troubleshooting methodology helps isolate configuration errors without unnecessary changes to working network components.

## Cisco IOS Commands Practiced

| Command | Purpose |
|---|---|
| configure terminal | Enter global configuration mode |
| interface gigabitEthernet | Select an interface |
| ip address | Configure IPv4 addressing |
| ipv6 address | Configure IPv6 addressing |
| no shutdown | Administratively enable an interface |
| ipv6 unicast-routing | Enable IPv6 packet forwarding |
| ip route | Configure an IPv4 static route |
| ipv6 route | Configure an IPv6 static route |
| show ip route | Verify the IPv4 routing table |
| show ipv6 route | Verify the IPv6 routing table |
| show ip interface brief | Verify IPv4 interface status |
| show ipv6 interface brief | Verify IPv6 interface status |
| show running-config | Inspect active configuration |
| copy running-config startup-config | Save router configuration |
| ping | Verify network connectivity |

## Skills Demonstrated

- Dual-stack network configuration
- IPv4 and IPv6 static routing
- Host route configuration
- Cisco IOS command-line administration
- Routing table analysis
- Network connectivity validation
- Structured network troubleshooting
- Technical documentation

## Download the Lab

[Download Cisco Packet Tracer Project](labs/CCNA_3.3_Lab03_IPv4_IPv6_Host_Routes.pkt)

## Previous CCNA Labs

- [Lab 01 — IPv4 Static Routing](https://github.com/BryceWhite1/CCNA-IPv4-Static-Routing-Lab)
- [Lab 02 — IPv6 Static Routing](https://github.com/BryceWhite1/CCNA-IPv6-Static-Routing-Lab)

## Author

**Bryce White**

- CompTIA Security+ Certified
- CompTIA Network+ Certified
- Computer Information Sciences Student
- CCNA Candidate

Part of my ongoing hands-on networking portfolio and CCNA certification preparation.
