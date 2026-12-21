# Small Enterprise Network — Cisco Packet Tracer Lab

A small two-site network built in Cisco Packet Tracer, covering VLANs, inter-VLAN routing, DHCP, OSPF, NAT and access control. Built while working through the Cisco CCNA (NetAcad) path.

![Topology](topology.jpg)

## Devices

| Device | Role |
| --- | --- |
| R1 | Edge router: router-on-a-stick for the three VLANs, DHCP, NAT, ACL, SSH |
| R2 | Branch router: branch LAN and a second DHCP pool |
| ISP | Simulated internet: loopback 8.8.8.8/32 as a remote host |
| S1 | Access switch: HR and IT ports, trunks to R1 and S2 |
| S2 | Access switch: Guests port, trunk to S1 |
| HR PC / IT PC / Guests PC / Branch PC | End hosts |

## Addressing

| Segment | Subnet | Gateway |
| --- | --- | --- |
| VLAN 10 — HR | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 — IT | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 — Guests | 192.168.30.0/24 | 192.168.30.1 |
| R1 ↔ R2 link | 10.0.0.0/30 | — |
| R2 branch LAN | 192.168.40.0/24 | 192.168.40.1 |
| R1 ↔ ISP link | 200.1.1.0/30 | — |

## What it does

- Three VLANs with 802.1Q trunks between S1 and S2, and between S1 and R1
- Router-on-a-stick on R1 with one subinterface per VLAN as the default gateway
- DHCP pools on R1 for the three VLANs and a separate pool on R2 for the branch
- OSPF area 0 between R1 and R2 so both sites route to each other
- NAT overload on R1 toward the ISP, with a default route to 200.1.1.2
- Extended ACL denying Guests access to HR and IT while still allowing internet access
- SSH-only VTY access on R1 (Telnet disabled)

## Tests

| Test | Expected | Result |
| --- | --- | --- |
| HR PC → IT PC (`ping 192.168.20.2`) | Replies | 3 of 4 replies; first packet lost to ARP |
| HR PC → 8.8.8.8 | Replies through NAT | 3 of 4 replies, TTL 254 |
| Guests PC → HR PC (`ping 192.168.10.2`) | Blocked | "Destination host unreachable" from 192.168.30.1 |
| HR PC → R1 (`ssh -l admin 192.168.10.1`) | SSH session | Logged in and reached the R1 CLI |

## Notes

- The ISP is a router with a loopback address standing in for a remote host, not a real internet connection.
- Credentials in the lab file are for the lab only and are not used anywhere else.

