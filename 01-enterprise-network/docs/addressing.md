# Addressing and port plan

## Routed links
| Subnet | Endpoint A | Endpoint B |
| --- | --- | --- |
| 12.1.1.0/30 | R1 G0/0 — 12.1.1.1 | R4 G0/0 — 12.1.1.2 |
| 12.1.1.4/30 | R1 G0/1 — 12.1.1.5 | R2 G0/0 — 12.1.1.6 |
| 12.1.1.8/30 | R4 G0/1 — 12.1.1.9 | R3 G0/1 — 12.1.1.10 |
| 12.1.1.12/30 | R2 G0/1 — 12.1.1.13 | R3 G0/0 — 12.1.1.14 |

## Client VLANs and observed final leases
| VLAN | Pool | Network | Gateway | Router subinterface | Final bindings |
| --- | --- | --- | --- | --- | --- |
| 10 | IT | 192.168.1.0/27 | 192.168.1.1 | R4 G0/2.10 | .4, .5 |
| 20 | IT-2 | 192.168.1.32/27 | 192.168.1.33 | R4 G0/2.20 | .34, .35 |
| 30 | Accounts | 192.168.1.64/27 | 192.168.1.65 | R2 G0/2.30 | .71, .72 |
| 40 | Accounts-2 | 192.168.1.96/27 | 192.168.1.97 | R2 G0/2.40 | .101, .102 |
| 50 | HR | 192.168.1.128/27 | 192.168.1.129 | R3 G0/2.50 | .131, .132 |
| 60 | HR-2 | 192.168.1.160/27 | 192.168.1.161 | R3 G0/2.60 | .162, .163 |

All client addresses have prefix 192.168.1; /27 mask is 255.255.255.224. DHCP exclusions on R1 reserve .1–.3, .33, .65–.67, .97, .129–.130 and .161.

## Server VLANs
| VLAN | Label in lab | Network | R1 gateway | Server IP | Switch5 access port |
| --- | --- | --- | --- | --- | --- | --- |
| 110 | H | 1.1.1.0/24 | 1.1.1.254 | 1.1.1.1 | Fa0/5 |
| 120 | HR | 2.2.2.0/24 | 2.2.2.254 | 2.2.2.2 | Fa0/4 |
| 130 | ACCOUNTS | 5.5.5.0/24 | 5.5.5.254 | 5.5.5.5 | Fa0/3 |
| 140 | GOOGLE (simulated) | 8.8.8.0/24 | 8.8.8.254 | 8.8.8.8 | Fa0/2 |

Native VLAN 99 is used on router subinterfaces and switch trunks without an IP address on router subinterfaces. Trunks use the default allowed VLAN range in the audited configuration.

## Switch ports and management
| Device | Router trunk | LACP Po1 members | Access VLANs | Management SVI / gateway |
| --- | --- | --- | --- | --- |
| Switch0 (IT primary) | Fa0/1 | Fa0/2–3 | 10: Fa0/4–5; 20: Fa0/6–7 | 192.168.1.2/27 / .1 |
| Switch1 (IT secondary) | — | Fa0/1–2 | 10: Fa0/3–4; 20: Fa0/5–6 | 192.168.1.3/27 / .1 |
| Switch2 (Accounts primary) | Fa0/1 | Fa0/2–4 | 30: Fa0/5–6; 40: Fa0/7–8 | 192.168.1.66/27 / .65 |
| Switch3 (Accounts secondary) | — | Fa0/1–3 | 30: Fa0/4–5; 40: Fa0/6–7 | 192.168.1.67/27 / .65 |
| Switch4 (HR) | Fa0/1 | — | 50: Fa0/2–3; 60: Fa0/4–5 | 192.168.1.130/27 / .129 |
| Switch5 (Servers) | Fa0/1 | — | 110/120/130/140 as above | None configured |

Device names follow topology labels; all six switches used the IOS hostname `Switch` in the supplied outputs.
