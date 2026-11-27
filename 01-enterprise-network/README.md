# 01 — Enterprise Network Infrastructure and Resilience
**Cisco Packet Tracer | CCNA practical training | 27 November 2026**

## Overview
This enterprise networking project connects IT, Accounts and HR departments to a centralised server infrastructure using Cisco Packet Tracer. It demonstrates Layer 2 switching, Layer 3 dynamic routing, VLAN segmentation, centralised DHCP services, network security and infrastructure resilience.

The network was configured, troubleshot and validated using Cisco IOS commands, ICMP connectivity tests, traceroute and controlled link-failure scenarios.
![Enterprise topology with inter-router links restored](topology.png)

## Scope and outcomes
| Component | Result |
| --- | --- |
| Devices | 4 Cisco 2911 routers, 6 Cisco 2960 switches, 12 workstations, 4 simulated servers |
| Segmentation | 6 departmental VLANs, 4 server VLANs and native VLAN 99 |
| Dynamic routing | Single-area OSPFv2 (area 0); four router-to-router adjacencies verified |
| IP services | 12 distinct DHCP client bindings across 6 pools (2 per pool) |
| Layer 3 resilience | R4–R1 link shutdown and restoration: OSPF cost 2 → 4 → 2; traceroute 3 → 5 → 3 hops |
| Layer 2 resilience | IT LACP bundle remained in use with one of two links disabled; STP path cost 12 → 19 → 12 |
| Layer 2 security | DHCP snooping configured; sample bindings verified on IT and HR switches |
| Connectivity | Selected inter-VLAN host and remote-server ICMP tests successful |

## Architecture
- **R1:** central DHCP server, server VLAN router-on-a-stick and OSPF routing.
- **R2:** Accounts VLANs 30/40 and DHCP relay.
- **R3:** HR VLANs 50/60 and DHCP relay.
- **R4:** IT VLANs 10/20 and DHCP relay.
- Router links form a diamond, with redundant paths and observed equal-cost multipath routes.
- IT and Accounts switch pairs use two-link and three-link LACP bundles respectively. Rapid PVST+ and PortFast are configured on the switches.
- Each department uses two /27 client subnets. The server VLANs use /24s; the inter-router links use /30s.

## Validation highlights
The IT switch EtherChannel remained operational after one member link was deliberately disabled. Connectivity was successfully tested during the failure, and both interfaces returned to the bundle following restoration. Cisco IOS verification commands confirmed the member-link status and corresponding STP path cost adjustment.
## Repository contents
- [Packet Tracer lab](01-Enterprise-Network-Infrastructure.pkt)
- [Addressing and port plan](docs/addressing.md)
- [Testing and troubleshooting report](docs/validation.md)
- [Cisco IOS configuration extracts](configurations/README.md)
- [Original test screenshots](evidence/README.md)

## Reproduce the lab
1. Open the `.pkt` file with Cisco Packet Tracer. Use Realtime mode and let routing converge.
2. Check router interfaces, routes and OSPF neighbours; check switch VLANs, trunks and EtherChannel state.
3. Inspect client DHCP configuration and R1 bindings. Use the addressing plan to choose ping targets.
4. Repeat the controlled OSPF and LACP failure tests in the validation report; restore interfaces before saving.

## Scope and limitations
This project was implemented in Cisco Packet Tracer to demonstrate enterprise networking concepts and practical CCNA competencies. IP addressing was selected for the lab environment. A production implementation would incorporate appropriate private addressing, additional security controls, monitoring and performance testing.

Supporting Cisco IOS configuration extracts and validation screenshots document the configurations and test results captured during the project.
