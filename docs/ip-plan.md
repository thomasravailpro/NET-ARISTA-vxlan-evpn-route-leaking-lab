# IP plan

## Switches

| Switch | AS | `Loopback0` (router ID, VTEP) |
|---|---|---|
| `SPINE1` | 65001 | `10.0.0.1/32` (not a VTEP) |
| `LEAF1` | 65011 | `10.0.0.10/32` |
| `LEAF2` | 65012 | `10.0.0.20/32` |

## Point-to-point links

| Subnet | Spine side | Leaf side |
|---|---|---|
| `172.16.0.0/30` | `SPINE1` Et1 `.1` | `LEAF1` Et1 `.2` |
| `172.16.0.4/30` | `SPINE1` Et2 `.5` | `LEAF2` Et2 `.6` |

## VLANs and VNIs

| VLAN | Subnet | Leaves | L2VNI | VRF | L3VNI |
|---|---|---|---|---|---|
| 10 | `192.168.10.0/24` | `LEAF1`, `LEAF2` | 10010 | `VRF-VLAN-SERVERS` | 50001 |
| 40 | `192.168.40.0/24` | `LEAF2` | 10040 | `VRF-VLAN-SERVERS` | 50001 |
| 20 | `192.168.20.0/24` | `LEAF2` | 10020 | `VRF-VLAN-SECU` | 50002 |

The gateway is `.1` in each subnet. The virtual MAC of the anycast gateway is `12:34:12:34:12:34`. VXLAN uses UDP port 1024 on both leaves (the standard port is 4789).

## Hosts

| Host | Address | Port |
|---|---|---|
| `HOST1` | `192.168.10.10/24` | `LEAF1` Et5 |
| `HOST2` | `192.168.10.20/24` | `LEAF2` Et5 |
| `HOST3` | `192.168.20.30/24` | `LEAF2` Et4 |
| `HOST4` | `192.168.40.40/24` | `LEAF2` Et3 |

## Route distinguishers and route targets

| Scope | `LEAF1` RD | `LEAF2` RD | Exported RT | Imported RT |
|---|---|---|---|---|
| VLAN 10 | `1:10010` | `2:10010` | `10:10` | `10:10` |
| VLAN 40 | | `2:10040` | `40:40` | `40:40` |
| `VRF-VLAN-SERVERS` | `1:50001` | `2:50001` | `50001:50001` | `50001:50001`, `50002:50002` |
| `VRF-VLAN-SECU` | | `2:50002` | `50002:50002` | `50001:50001`, `50002:50002` |

VLAN 20 exists only on `LEAF2`, so it is not declared under `router bgp`. `LEAF1` reaches it with the type 5 route of its subnet.

## Exported subnets

| Prefix list | Subnets |
|---|---|
| `LEAKING-SERVERS` | `192.168.10.0/24` on both leaves, `192.168.40.0/24` on `LEAF2` |
| `LEAKING-SECU` | `192.168.20.0/24` |
