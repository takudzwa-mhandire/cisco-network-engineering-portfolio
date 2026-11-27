# 01 — Enterprise Network Infrastructure and Resilience
**Cisco Packet Tracer | CCNA practical training | 27 November 2026**

## Overview
This simulated enterprise network connects IT, Accounts and HR departments to a central server segment. The lab demonstrates Layer 2 switching, Layer 3 routing, centralised IP address assignment and resilience under controlled link failures. It was developed as part of CCNA practical training and validated using Cisco IOS show commands, ICMP and traceroute.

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
From IT PC01, all four tested gateway destinations and all four servers were reachable. Initial server pings lost the first packet, consistent with (but not proven to be) ARP resolution; repeat tests returned 4/4 replies from each server. IT PC03 also reached its own gateway, a workstation in another VLAN and a remote server with 4/4 replies each.

The direct R4–R1 link was deliberately shut down. After reconvergence, traffic reached the simulated server at 8.8.8.8 through R4 → R3 → R2 → R1, with 4/4 ICMP replies. Restoring the link returned the original shorter path. Convergence time and packet loss during transition were not measured.

The IT switch EtherChannel remained operational after one member link was shut down; both members returned to the bundle on restoration. The operator reported successful pings during this failure; the CLI evidence documents the link state and STP cost, but no time-correlated ping screenshot was supplied.

DHCP troubleshooting included identifying APIPA addresses, checking routing and port assignments, temporarily isolating DHCP snooping, testing an alternative relay target and checking endpoints for static configuration. The final DHCP server output confirmed twelve distinct bindings. The exact cause of the initial HR DHCP failures was not conclusively isolated. Snooping bindings were not captured for every client.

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
This is an isolated educational simulation. Public-looking IP addresses (including 12.1.1.x and 8.8.8.8) are lab addresses, not a claim of Internet connectivity or a recommended production addressing plan. The simulated server labelled Google is not a real Google service. There is no default Internet route or DNS service demonstrated here. No production deployment, real throughput, continuous availability, or exhaustive end-to-end/security testing is claimed. The final Packet Tracer binary is the supplied file; the accompanying IOS extracts are based on recorded CLI output and are not a direct extraction of its final saved state.
