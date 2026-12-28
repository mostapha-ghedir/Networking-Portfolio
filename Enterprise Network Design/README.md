# Enterprise Network Design (Cisco Packet Tracer)

A segmented company network with centralised routing, internal services, wireless access and layered security.

**Author:** Mostafa Ghedir

![Topology](screenshots/topology.png)

## Features

- 8 VLANs: Admin, HR, Finance, IT, Sales, Servers, Guest, Management
- Inter-VLAN routing and DHCP on a Layer 3 core switch
- LACP EtherChannel trunks and Rapid PVST+
- OSPF between core and edge router, NAT/PAT to the Internet
- DNS, Web, Mail, NTP and Syslog servers
- Separate staff and guest Wi-Fi (WPA2)
- Security: extended ACLs, SSH limited to IT, DHCP Snooping, Dynamic ARP Inspection, Port Security, BPDU Guard, unused ports shut down

## Addressing

| VLAN | Name | Subnet | Addressing |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | DHCP |
| 20 | HR | 192.168.20.0/24 | DHCP |
| 30 | FINANCE | 192.168.30.0/24 | DHCP |
| 40 | IT | 192.168.40.0/24 | DHCP |
| 50 | SALES | 192.168.50.0/24 | DHCP |
| 60 | SERVERS | 192.168.60.0/24 | Static |
| 70 | GUEST | 192.168.70.0/24 | DHCP |
| 99 | MGMT | 192.168.99.0/24 | Static |

## Access policy

| Source | Allowed | Blocked |
|---|---|---|
| IT | Everything, including SSH to devices | |
| Admin | Servers, departments, Internet | Device management |
| HR, Finance, Sales | DNS, Web, Mail, Internet | Starting connections to other departments |
| Guest | DNS, Internet | All other internal access |

## Test results

| Test | Expected | Result |
|---|---|---|
| PCs receive DHCP addresses | Success | Pending |
| HR pings Admin | Blocked | Pending |
| Admin pings HR | Success | Pending |
| HR opens www.company.local | Success | Pending |
| HR emails admin@company.local | Success | Pending |
| Guest pings an internal host | Blocked | Pending |
| Guest pings 8.8.8.8 | Success | Pending |
| IT connects to a switch with SSH | Success | Pending |
| HR connects to a switch with SSH | Blocked | Pending |
| One EtherChannel cable removed | Network stays up | Pending |

## Troubleshooting log

**Problem:** PCs showed `DHCP request failed`.

**Diagnosis:** `show etherchannel summary` showed every Port-channel down with suspended members, `show interfaces trunk` was empty, and CDP reported a native VLAN mismatch with access port Fa0/1.

**Cause:** The core switch uplinks were cabled to PC ports instead of Fa0/23-24.

**Fix:** Recabled the uplinks and re-enabled the access ports.

## Repository layout

- `enterprise-network.pkt`: Packet Tracer file
- `configs/`: running configuration of each device
- `screenshots/`: topology and test evidence

Lab passwords in the configurations are for this simulation only.
