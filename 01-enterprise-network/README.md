# 01 — Enterprise Network Infrastructure and Resilience

**Cisco Packet Tracer | CCNA Practical Project | 27 November 2026**

## Overview

This enterprise networking project connects IT, Accounts and HR departments to a centralised server infrastructure using Cisco Packet Tracer. It demonstrates Layer 2 switching, Layer 3 dynamic routing, VLAN segmentation, centralised DHCP services, network security and infrastructure resilience.

The network was configured, troubleshot and validated using Cisco IOS commands, ICMP connectivity tests, traceroute and controlled link-failure scenarios.

## Network Topology

![Enterprise Network Topology](topology.png)

## Scope and Outcomes

| Component | Result |
|---|---|
| Devices | 4 Cisco 2911 routers, 6 Cisco 2960 switches, 12 workstations and 4 servers |
| Segmentation | 6 departmental VLANs, 4 server VLANs and native VLAN 99 |
| Dynamic routing | Single-area OSPFv2 (Area 0); four router-to-router adjacencies verified |
| IP services | 12 successful DHCP client allocations across 6 pools |
| Layer 3 resilience | OSPF cost 2 → 4 → 2; traceroute 3 → 5 → 3 hops |
| Layer 2 resilience | LACP EtherChannel member-link failure and restoration; STP cost 12 → 19 → 12 |
| Layer 2 security | DHCP snooping configured and sample client bindings verified |
| Connectivity | Successful inter-VLAN and remote-server connectivity tests |

## Architecture

- **R1:** Centralised DHCP server, server VLAN router-on-a-stick and OSPF routing.
- **R2:** Accounts VLANs 30/40 and DHCP relay.
- **R3:** HR VLANs 50/60 and DHCP relay.
- **R4:** IT VLANs 10/20 and DHCP relay.
- Redundant diamond routing topology with equal-cost multipath routing.
- Two-link and three-link LACP EtherChannel implementations in the IT and Accounts departments respectively.
- Rapid PVST+ and PortFast configured on access switches.
- Management SVIs and default gateways configured on departmental switches.
- IPv4 addressing using /27 departmental subnets, /24 server networks and /30 inter-router links.

## Technologies and Skills

- Cisco IOS configuration and verification
- IPv4 addressing and subnetting
- VLAN segmentation
- IEEE 802.1Q trunking
- Router-on-a-stick inter-VLAN routing
- OSPFv2 dynamic routing
- Equal-Cost Multipath (ECMP)
- LACP EtherChannel
- Rapid PVST+ and PortFast
- Switch Virtual Interfaces (SVIs)
- Centralised DHCP and DHCP relay
- DHCP snooping
- Network troubleshooting
- Network resilience and failover testing

## Validation Highlights

### Network Connectivity

Successfully verified connectivity between selected departmental workstations, VLAN gateways and all four servers from the IT department. Repeat server connectivity tests achieved 0% packet loss.

### OSPF Failover and Restoration

The direct R4–R1 connection was deliberately disabled to test network resilience.

OSPF automatically reconverged and selected an alternative routing path through R3 and R2. Connectivity to the destination server was successfully verified following reconvergence.

| Parameter | Normal | Link Failure | Restored |
|---|---|---|---|
| OSPF neighbours on R4 | 2 | 1 | 2 |
| OSPF path cost | 2 | 4 | 2 |
| Traceroute hops | 3 | 5 | 3 |
| Server reachability | Successful | Successful | Successful |

### EtherChannel Resilience

The IT switch EtherChannel remained operational after one member link was deliberately disabled. Connectivity was successfully tested during the failure, and both interfaces returned to the bundle following restoration.

Cisco IOS verification commands confirmed the member-link status and corresponding STP path cost adjustment.

| Parameter | Normal | Link Failure | Restored |
|---|---|---|---|
| Active member links | 2 | 1 | 2 |
| Port-channel status | SU | SU | SU |
| STP path cost | 12 | 19 | 12 |

### DHCP Troubleshooting and Validation

Investigated DHCP allocation issues through a structured troubleshooting process involving:

- Identification of APIPA addressing.
- Verification of routing and physical connectivity.
- Verification of VLAN assignments and trunk configurations.
- DHCP relay configuration checks.
- Isolation and testing of DHCP snooping.
- Testing an alternative DHCP relay destination.
- Identification of workstations retaining static IP configurations.

Successful DHCP allocation was ultimately verified for all 12 workstations across all six departmental subnets.

The exact cause of the initial HR DHCP failure was not conclusively isolated.

## Repository Contents

- [Packet Tracer lab](01-Enterprise-Network-Infrastructure.pkt)
- [Addressing and port plan](docs/addressing.md)
- [Testing and troubleshooting report](docs/validation.md)
- [Cisco IOS configuration extracts](configurations/README.md)
- [Original test screenshots](evidence/README.md)

## Reproduce the Lab

1. Open the `.pkt` file using Cisco Packet Tracer.
2. Use Realtime mode and allow routing to converge.
3. Verify router interfaces, routing tables and OSPF neighbours.
4. Verify VLANs, trunk interfaces and EtherChannel configurations.
5. Inspect DHCP client configurations and server bindings.
6. Perform connectivity tests using ping and traceroute.
7. Repeat the controlled OSPF and EtherChannel failure tests.
8. Restore all interfaces before saving the configuration.

## Lab Environment and Design Considerations

This project was implemented in Cisco Packet Tracer to demonstrate enterprise networking concepts and practical CCNA competencies.

IP addressing was selected for the lab environment. A production implementation would incorporate appropriate addressing, additional security controls, monitoring and performance testing.

Supporting Cisco IOS configuration extracts and validation screenshots document the configurations and test results captured during the project.
