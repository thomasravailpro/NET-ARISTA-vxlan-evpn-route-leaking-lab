# Validation

Captured on the running lab, on EOS 4.33.1.1F. Outputs are shortened.

## 1. The leaves see each other

```text
LEAF1#show vxlan vtep
VTEP            Tunnel Type(s)
--------------- --------------
10.0.0.20       unicast, flood
```

## 2. The spine keeps the next hop

The type 5 routes come from the spine, `10.0.0.1`, but their next hop is still the VTEP of `LEAF2`. The first route belongs to `VRF-VLAN-SERVERS`, the second to `VRF-VLAN-SECU`:

```text
LEAF1#show bgp evpn route-type ip-prefix ipv4 detail
BGP routing table entry for ip-prefix 192.168.10.0/24, Route Distinguisher: 2:50001
  65001 65012
    10.0.0.20 from 10.0.0.1 (10.0.0.1)
      Extended Community: Route-Target-AS:50001:50001 TunnelEncap:tunnelTypeVxlan EvpnRouterMac:52:54:00:e0:8f:7d
      VNI: 50001
BGP routing table entry for ip-prefix 192.168.20.0/24, Route Distinguisher: 2:50002
  65001 65012
    10.0.0.20 from 10.0.0.1 (10.0.0.1)
      Extended Community: Route-Target-AS:50002:50002 TunnelEncap:tunnelTypeVxlan EvpnRouterMac:52:54:00:e0:8f:7d
      VNI: 50002
```

## 3. Leaking between leaves

`LEAF1` has only `VRF-VLAN-SERVERS`, but it reaches the subnet of the other VRF with VNI 50002:

```text
LEAF1#show ip route vrf VRF-VLAN-SERVERS
 C        192.168.10.0/24
           directly connected, Vlan10
 B E      192.168.20.0/24 [200/0]
           via VTEP 10.0.0.20 VNI 50002 router-mac 52:54:00:e0:8f:7d local-interface Vxlan1
 B E      192.168.40.0/24 [200/0]
           via VTEP 10.0.0.20 VNI 50001 router-mac 52:54:00:e0:8f:7d local-interface Vxlan1
```

## 4. Leaking inside LEAF2

The routes marked `B L` come from the other VRF:

```text
LEAF2#show ip route vrf VRF-VLAN-SECU
 B L      192.168.10.0/24 (source VRF VRF-VLAN-SERVERS)
           directly connected, Vlan10 (egress VRF VRF-VLAN-SERVERS)
 C        192.168.20.0/24
           directly connected, Vlan20
 B L      192.168.40.0/24 (source VRF VRF-VLAN-SERVERS)
           directly connected, Vlan40 (egress VRF VRF-VLAN-SERVERS)
```

## 5. Host tests

| Test | Path | Result |
|---|---|---|
| `HOST1` pings `HOST2` | VLAN 10, L2VNI | 5 of 5 |
| `HOST1` pings `HOST4` | VLAN 10 to VLAN 40, same VRF | 5 of 5 |
| `HOST1` pings `HOST3` | SERVERS to SECU, between leaves | 5 of 5 |
| `HOST3` pings `HOST1` | SECU to SERVERS, between leaves | 5 of 5 |
| `HOST3` pings `HOST2` and `HOST4` | SECU to SERVERS, inside `LEAF2` | 5 of 5 each |
| `HOST4` pings `HOST1`, `HOST2` and `HOST3` | All cases above | 5 of 5 each |
