# Hotel Network Design and Implementation

**Platform:** Cisco Packet Tracer  
**Project:** Vic Modern Hotel – Multi-Floor Network

## Project overview
Designed a three-floor hotel network with three routers, three floor switches, and eight department VLANs. The network uses Router-on-a-Stick for inter-VLAN routing, OSPF for routing between floors, DHCP pools for department clients, serial point-to-point links, SSH management configuration, and switch port-security configuration on the IT floor.

## Department VLAN and IP plan

| Floor | Department | VLAN | Network | Gateway shown in router config |
|---|---|---:|---|---|
| 3 | IT | 10 | 192.168.1.0/24 | 192.168.1.1 |
| 3 | Admin | 20 | 192.168.2.0/24 | 192.168.2.1 |
| 2 | Sales | 30 | 192.168.3.0/24 | 192.168.3.1 |
| 2 | HR | 40 | 192.168.4.0/24 | 192.168.4.1 |
| 2 | Finance | 50 | 192.168.5.0/24 | 192.168.5.1 |
| 1 | Logistics | 60 | 192.168.6.0/24 | 192.168.6.1 |
| 1 | Store | 70 | 192.168.7.0/24 | 192.168.7.1 |
| 1 | Reception | 80 | 192.168.8.0/24 | 192.168.8.1 |

## Main technologies
- VLAN segmentation and 802.1Q trunking
- Router-on-a-Stick
- IPv4 addressing and subnetting
- OSPF, process 1, area 0
- DHCP
- Serial WAN links
- SSH configuration
- Sticky MAC / port-security configuration
- Wireless endpoints and department printers (shown in the project topology)

## OSPF verification evidence
The user supplied this live output from `F2-Router#do show ip ospf neighbor`:

| Neighbor ID | State | Neighbor address | Local interface |
|---|---|---|---|
| 192.168.2.1 | FULL | 10.10.10.2 | Serial0/2/0 |
| 192.168.8.1 | FULL | 10.10.10.6 | Serial0/2/1 |

This confirms that F2-Router has formed FULL OSPF adjacencies with two neighbors at the time of the captured command. It does not, by itself, prove end-to-end reachability for every department or that all routers have complete adjacencies.

## Repository structure
- `Packet-Tracer/` – original `.pkt` file
- `Configurations/` – running-config snapshots for all three routers and all three switches
- `Documentation/Configuration-Review.md` – configuration analysis and items to validate
- `Documentation/Testing-and-Verification.md` – verification checklist
- `Screenshots/` – add screenshots of topology and test outputs

## Important configuration review notes
Review `Documentation/Configuration-Review.md` before final submission. The original configuration snapshots showed a duplicate serial IP on F2 and F3 before the later OSPF output showed the F2 neighbor at 10.10.10.2. The current live neighbor output is consistent with the duplicate having been corrected on the active topology, but upload the updated F3 running-config to replace the older snapshot and confirm it. The Floor 3 switch also needs an operational port-security check.

## Suggested verification commands

Routers:
```cisco
show ip ospf neighbor
show ip route ospf
show ip interface brief
show ip dhcp binding
```

Switches:
```cisco
show vlan brief
show interfaces trunk
show port-security
```

Also test DHCP on representative clients, ping between departments on different floors, SSH access, wireless connectivity, and printer reachability. Only mark tests as passed when you have captured evidence.
