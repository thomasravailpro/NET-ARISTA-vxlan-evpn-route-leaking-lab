# Architecture

![Lab topology](images/topology.svg)

## 1. BGP design

Every switch has its own AS, so all sessions are eBGP:

- **Underlay:** IPv4 on the `/30` links, to reach the loopbacks.
- **Overlay:** EVPN between the `Loopback0` addresses, which are also the VTEP addresses. The spine is not a VTEP, and it passes the EVPN routes on with their original next hop.

## 2. L2VNI and L3VNI

| Traffic | VNI | EVPN route |
|---|---|---|
| Inside VLAN 10, between the leaves | L2VNI 10010 | Type 2, MAC address |
| Between subnets, through a VRF | L3VNI 50001 or 50002 | Type 5, IP prefix, and type 2 for the hosts already known |

## 3. Route leaking

A VRF installs an EVPN route only if it imports its route target. Normally, each VRF imports its own. Here, each one also imports the other:

| VRF | Exports | Imports |
|---|---|---|
| `VRF-VLAN-SERVERS` | `50001:50001` | `50001:50001` and `50002:50002` |
| `VRF-VLAN-SECU` | `50002:50002` | `50001:50001` and `50002:50002` |

The leaking takes two forms:

- **Between leaves:** `LEAF1` receives `192.168.20.0/24` as a type 5 route with VNI 50002. It sends the traffic to `LEAF2` with this VNI, although `VRF-VLAN-SECU` does not exist on `LEAF1`.
- **Inside a leaf:** both VRFs exist on `LEAF2`, so it copies the routes locally. They appear as `B L`, for VRF leaked.

## 4. Export control

A route map on each VRF filters what it exports, with a prefix list of the allowed subnets. The filter applies to all the type 5 routes of the VRF, not only to the leaked ones. A subnet missing from the list is not announced to the other leaf either, even inside the same VRF.

## 5. Limits

Leaking connects the VRFs, but it does not filter the traffic: every host of one VRF can reach every host of the other. To control the flows, use a firewall between the VRFs instead.
