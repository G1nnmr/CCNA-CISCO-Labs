# #02 — Single-Area OSPF (`Area 0`) & Routing Verification

[← Back to Topics & Labs](../README.md)

## Overview
Configure multi-router IPv4 reachability using single-area OSPF (`process 1`, `area 0`) across point-to-point links and LAN segments, then verify neighbor adjacency and routing table convergence.

* **Packet Tracer File:** [`../pkt/02-ospf-single-area.pkt`](../pkt/02-ospf-single-area.pkt)
* **Verification Screenshot:** ![OSPF Neighbor State](../screenshots/02-ospf-neighbor.png)

## Addressing & Interfaces

| Device | Interface | IP Address / Mask | Role / Peer |
| :--- | :--- | :--- | :--- |
| **R1** | `G0/0/0` | `192.168.10.1 / 24` | LAN Gateway (`VLAN 10`) |
| **R1** | `S0/1/0` | `192.168.1.1 / 30` | Serial Link to `R2` |
| **R2** | `S0/1/0` | `192.168.1.2 / 30` | Serial Link to `R1` |

## Core CLI Configuration
```ios
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.3 area 0
 passive-interface GigabitEthernet0/0/0


