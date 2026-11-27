# Original Packet Tracer evidence

Screenshots supplied by the lab operator. Additional switch and router CLI outputs were supplied in text and summarised in the configuration extracts and validation report.

| Screenshot | What it shows |
| --- | --- |
| [01-initial-link-down.png](01-initial-link-down.png) | Original topology before R1–R4 link restoration |
| [02-it-client-dhcp.png](02-it-client-dhcp.png) | IT PC01 DHCP configuration |
| [03-server-pings.png](03-server-pings.png) | Four server pings after repeat |
| [04-baseline-traces.png](04-baseline-traces.png) | Normal traceroutes |
| [05-ospf-failure-ping-trace.png](05-ospf-failure-ping-trace.png) | Ping and traceroute after R4–R1 shutdown |
| [06-ospf-failure-routing.png](06-ospf-failure-routing.png) | R4 neighbour and route table during failure |
| [07-ospf-restored-trace.png](07-ospf-restored-trace.png) | Three-hop trace after link restoration |
| [08-lacp-restoration.png](08-lacp-restoration.png) | Both LACP members restored and STP cost 12 |
| [09-it-vlan20-dhcp.png](09-it-vlan20-dhcp.png) | IT PC03 DHCP configuration |
| [10-it-vlan20-pings.png](10-it-vlan20-pings.png) | Inter-VLAN PC-to-PC and server pings |
| [11-hr-vlan50-apipa.png](11-hr-vlan50-apipa.png) | Initial HR VLAN 50 DHCP failure |
| [12-hr-vlan60-apipa.png](12-hr-vlan60-apipa.png) | Initial HR VLAN 60 DHCP failure |
| [13-hr-router-to-dhcp-server.png](13-hr-router-to-dhcp-server.png) | R3 reachability to both R1 helper destinations |
| [14-dhcp-server-to-hr-gateways.png](14-dhcp-server-to-hr-gateways.png) | R1 reachability to both HR gateways |
| [15-hr-vlan50-recovered.png](15-hr-vlan50-recovered.png) | HR PC01 valid address |
| [16-hr-vlan60-recovered.png](16-hr-vlan60-recovered.png) | HR PC03 valid DHCP address |
| [17-hr-snooping-enabled.png](17-hr-snooping-enabled.png) | Snooping enabled; initially empty binding table |
| [18-hr-vlan50-snooping-binding.png](18-hr-vlan50-snooping-binding.png) | Learned HR VLAN 50 binding |
| [19-final-12-dhcp-bindings.png](19-final-12-dhcp-bindings.png) | Final 12 automatic leases |
