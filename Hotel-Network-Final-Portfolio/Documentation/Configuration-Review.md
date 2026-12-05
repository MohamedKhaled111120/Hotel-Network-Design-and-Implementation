# Configuration Review – Hotel Network

This report is based on the six uploaded `show running-config` files plus the later live OSPF-neighbor output supplied from F2-Router.

## Router configuration summary

### F1-Router
- G0/0.60: VLAN 60, 192.168.6.1/24 (Logistics)
- G0/0.70: VLAN 70, 192.168.7.1/24 (Store)
- G0/0.80: VLAN 80, 192.168.8.1/24 (Reception; pool name is spelled `Resption`)
- DHCP pools exist for all three departments; their gateway IPs are excluded.
- S0/2/0: 10.10.10.9/30, clock rate 64000.
- S0/2/1: 10.10.10.6/30.
- OSPF process 1, area 0.
- The OSPF statement `network 192.0.0.0 0.255.255.255 area 0` is broad; specific department network statements would be clearer.
- VTY lines use local login and SSH transport.

### F2-Router
- G0/0.30: VLAN 30, 192.168.3.1/24 (Sales)
- G0/0.40: VLAN 40, 192.168.4.1/24 (HR)
- G0/0.50: VLAN 50, 192.168.5.1/24 (Finance)
- DHCP pools exist for all three departments; gateway IPs are excluded.
- S0/2/0: 10.10.10.1/30.
- S0/2/1: 10.10.10.5/30, clock rate 64000.
- OSPF process 1, area 0.
- VTY lines use local login and SSH transport.

### F3-Router
- G0/0.10: VLAN 10, 192.168.1.1/24 (IT)
- G0/0.20: VLAN 20, 192.168.2.1/24 (Admin)
- DHCP pools exist for IT and Admin; gateway IPs are excluded.
- Original uploaded snapshot showed S0/2/0 as 10.10.10.1/30 and S0/2/1 as 10.10.10.10/30.
- OSPF process 1, area 0.
- VTY 1–15 use local login and SSH transport; VTY 0 is separately configured with `login`, with no SSH transport shown in that snapshot.

## Switch configuration summary

### Floor 1
- Fa0/2–Fa0/3: VLAN 60
- Fa0/4–Fa0/5: VLAN 70
- Fa0/6–Fa0/8: VLAN 80
- Fa0/24: trunk

### Floor 2
- Fa0/2–Fa0/3: VLAN 30
- Fa0/4–Fa0/5: VLAN 40
- Fa0/6–Fa0/8: VLAN 50
- Fa0/24: trunk

### Floor 3
- Fa0/2–Fa0/3: VLAN 10
- Fa0/4–Fa0/6: VLAN 20
- Fa0/2 contains `switchport port-security mac-address sticky`.
- Fa0/24: trunk

## OSPF live result supplied after the configuration snapshots

F2-Router displayed two neighbors in `FULL` state:
- Neighbor ID 192.168.2.1 at 10.10.10.2 through Serial0/2/0.
- Neighbor ID 192.168.8.1 at 10.10.10.6 through Serial0/2/1.

This proves two OSPF adjacencies from F2 at the time of the command. The 10.10.10.2 neighbor address is consistent with the F3-side serial address having been changed from the earlier uploaded snapshot. The newer F3 `show running-config` was not supplied, so replace the old F3 snapshot after exporting its current configuration.

## Items to validate before calling the project complete

1. **Refresh F3 router configuration:** the old F3 file had S0/2/0 set to 10.10.10.1/30, while the later F2 neighbor output sees 10.10.10.2. Export a fresh F3 `show running-config`.
2. **Floor 1 OSPF scope:** consider replacing the broad `192.0.0.0 0.255.255.255` statement with the three specific department networks.
3. **Floor 3 port security:** sticky MAC appears in the snapshot, but the `switchport port-security`, maximum MAC count, and violation mode are not shown. Verify with `show port-security interface fa0/2`.
4. **SSH:** config has local VTY login and SSH transport, but successful SSH access and RSA key state are not evidenced.
5. **VLAN/trunk operation:** verify with `show vlan brief` and `show interfaces trunk`.
6. **DHCP DNS option:** pools advertise the gateway as DNS server; the config does not prove a DNS service is active there.

## Further tests
- `show ip route ospf` on each router.
- `show ip ospf neighbor` on F1 and F3 as well as F2.
- DHCP lease on a client in each department.
- Ping between departments on different floors.
- SSH from the IT Test-PC to each router.
- Wireless client association, DHCP, and ping.
- Printer reachability from the relevant department.
