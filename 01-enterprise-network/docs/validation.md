# Validation and troubleshooting report
**Environment:** Cisco Packet Tracer; tests performed on 27 November 2026.

## 1. Baseline device audit
All four routers showed operational routed links and two FULL OSPF neighbours each (four unique adjacencies). All six switches reported operational native-VLAN-99 trunks, and the IT and Accounts switch pairs reported LACP `Po1(SU)` with all members bundled `(P)`. Rapid PVST+ showed forwarding trunks. Relevant commands: `show ip interface brief`, `show ip route`, `show ip ospf neighbor`, `show vlan brief`, `show interfaces trunk`, `show etherchannel summary`, `show spanning-tree`, `show run`.

## 2. ICMP and traceroute
| Source | Destination | Final result |
| --- | --- | --- |
| IT PC01 (.4) | 192.168.1.1, .33, .65, .129 | 4/4 each |
| IT PC01 (.4) | 1.1.1.1, 2.2.2.2, 5.5.5.5, 8.8.8.8 | 4/4 each on repeat; initial 3/4 each |
| IT PC03 (.34) | 192.168.1.33, 192.168.1.4, 8.8.8.8 | 4/4 each |

Baseline traceroute from IT PC01 to 8.8.8.8: 192.168.1.1 → 12.1.1.1 → 8.8.8.8. Trace to Accounts gateway: 192.168.1.1 → 12.1.1.10 → 192.168.1.65.

## 3. OSPF resilience
On R4, shut down G0/0 (`conf t`, `int g0/0`, `shutdown`, `end`). After reconvergence, ping and trace from IT PC01 to 8.8.8.8. Collect `show ip ospf neighbor` and `show ip route` on R4. Restore the interface using `no shutdown` and verify again; save after restoration.

| Metric | Baseline | Link disabled | Restored |
| --- | --- | --- | --- |
| R4 neighbours | 2 | 1 | 2 |
| Next hop for 8.8.8.0/24 | 12.1.1.1 | 12.1.1.10 | 12.1.1.1 |
| Interface | G0/0 | G0/1 | G0/0 |
| OSPF AD / cost | 110 / 2 | 110 / 4 | 110 / 2 |
| Trace hop count | 3 | 5 | 3 |
| ICMP | 4/4 | 4/4 after reconvergence | Trace completed; post-restoration ping count not captured |

Failure trace: 192.168.1.1 → 12.1.1.10 → 12.1.1.13 → 12.1.1.5 → 8.8.8.8. This demonstrates recovery after reconvergence, not lossless transition.

## 4. LACP resilience
On Switch0, shut down Fa0/2, check `show etherchannel summary` and `show spanning-tree vlan 10`, then restore Fa0/2. Save after restoration.

| Metric | Baseline | Link disabled | Restored |
| --- | --- | --- | --- |
| Fa0/2 | P | D | P |
| Fa0/3 | P | P | P |
| Po1 | SU | SU | SU |
| STP root path cost | 12 | 19 | 12 |
| Nominal aggregate link capacity | 200 Mbps | 100 Mbps | 200 Mbps |

The operator confirmed successful pings during the disabled-member test. There is no separately timestamped screenshot of those pings during failure, so packet-loss figures are not asserted. Link capacity is nominal, not a measured throughput result.

## 5. DHCP investigation
1. R1 initially showed only Accounts bindings. IT PC01 subsequently obtained .4 and IT PC03 obtained .34. Switch0 learned snooping bindings for both VLANs.
2. HR PC01 and PC03 displayed 169.254.x.x addresses without gateways, confirming DHCP allocation failure at that point.
3. R3 could ping both R1 addresses (5/5 each). R1 could ping both HR VLAN gateways (5/5 each). HR trunk and access ports were operational; Fa0/1 was trusted; no snooping bindings existed.
4. During a temporary snooping-isolation test, the two HR PCs obtained .131 and .162. Snooping was re-enabled. An alternative R1 helper target (12.1.1.5 instead of 12.1.1.1) was proposed and tested in the troubleshooting sequence; the final R3 running configuration was not supplied for independent confirmation of the change.
5. HR PC02 obtained .132 and Switch4 learned a VLAN 50 snooping binding on Fa0/3 with snooping enabled. The operator identified additional workstations still set to static addressing and switched them to DHCP.
6. Final R1 output shows 12 distinct automatic leases: .4, .5, .34, .35, .71, .72, .101, .102, .131, .132, .162, .163 (all 192.168.1.x). Two clients per pool.

**Outcome:** address allocation recovered for all six pools. Endpoint static configuration explained some missing leases, but the initial APIPA failures do not have a conclusively proven root cause. HR VLAN 60 snooping bindings with snooping enabled were not captured in the supplied evidence; final all-client DHCP bindings are server-side evidence, not proof of every snooping binding.

## 6. Remaining validation / production improvements
- Recheck final R3 helper addresses and HR switch snooping bindings directly from the saved lab.
- Verify all client-to-client paths, management SVIs and DHCP snooping enforcement against a simulated rogue server if desired.
- Consider explicit STP root placement, trunk VLAN allowlists, unused-port shutdown and a dedicated management VLAN as future hardening. No such changes are claimed here.
- Use private/documentation addressing for a production-style redesign, and validate separately. This lab does not implement real Internet access or prove DNS functionality.
