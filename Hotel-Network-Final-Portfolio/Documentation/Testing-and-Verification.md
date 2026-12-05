# Testing and Verification Checklist

| Test | Command / Method | Current evidence/status |
|---|---|---|
| VLAN membership | `show vlan brief` on each switch | Not supplied yet |
| Trunk operation | `show interfaces trunk` | Configured on Fa0/24; operational state not supplied |
| Router interfaces | `show ip interface brief` | Not supplied yet |
| OSPF neighbors on F2 | `show ip ospf neighbor` | Two neighbors reported FULL |
| OSPF neighbors on F1/F3 | `show ip ospf neighbor` | Not supplied yet |
| OSPF routes | `show ip route ospf` | Not supplied yet |
| DHCP leases | `show ip dhcp binding` | Pools configured; lease output not supplied |
| Floor 3 port security | `show port-security interface fa0/2` | Sticky MAC command present; operational state unverified |
| Inter-VLAN / inter-floor ping | Ping between department PCs | Not supplied yet |
| SSH remote access | SSH from IT Test-PC to routers | Config present; login not tested in supplied evidence |
| Wireless connectivity | Associate client, obtain DHCP, ping | Not supplied yet |
| Printer reachability | Ping department printers | Not supplied yet |

Do not mark pending tests as passed until command output or screenshots have been captured.
