# Build guide

The complete files are in [`configs/`](../configs/). All values are in the [IP plan](ip-plan.md).

## 1. Enable the multi-agent routing model

EVPN on EOS needs it, and it takes effect only after a reload.

```text
service routing protocols model multi-agent
```

## 2. Underlay

One eBGP session per link. On `LEAF1`:

```text
interface Ethernet1
   no switchport
   ip address 172.16.0.2/30
!
interface Loopback0
   ip address 10.0.0.10/32
!
route-map ANNOUNCE-LO0 permit 10
   match interface Loopback0
!
router bgp 65011
   router-id 10.0.0.10
   neighbor 172.16.0.1 remote-as 65001
   redistribute connected route-map ANNOUNCE-LO0
```

**Check:** `show ip bgp summary` shows the session as `Estab`, and the leaves can ping each other's loopback.

## 3. EVPN overlay

```text
router bgp 65011
   neighbor 10.0.0.1 remote-as 65001
   neighbor 10.0.0.1 update-source Loopback0
   neighbor 10.0.0.1 ebgp-multihop 3
   neighbor 10.0.0.1 send-community extended
   !
   address-family evpn
      neighbor 10.0.0.1 activate
   !
   address-family ipv4
      no neighbor 10.0.0.1 activate
```

**Check:** `show bgp evpn summary` shows the session as `Estab`.

## 4. L2VNI: extend VLAN 10

On both leaves, with a different RD on each:

```text
vlan 10
!
interface Vxlan1
   vxlan source-interface Loopback0
   vxlan udp-port 1024
   vxlan vlan 10 vni 10010
!
router bgp 65011
   vlan 10
      rd 1:10010
      route-target both 10:10
      redistribute learned
```

**Check:** `show vxlan vtep` lists the other leaf, and `HOST1` pings `HOST2`.

## 5. L3VNI: route inside each VRF

On `LEAF1`. `LEAF2` follows the same model, with VLAN 40 in the same VRF, and VLAN 20 in `VRF-VLAN-SECU` with VNI 50002.

```text
vrf instance VRF-VLAN-SERVERS
!
ip virtual-router mac-address 12:34:12:34:12:34
ip routing vrf VRF-VLAN-SERVERS
!
interface Vlan10
   vrf VRF-VLAN-SERVERS
   ip address virtual 192.168.10.1/24
!
interface Vxlan1
   vxlan vrf VRF-VLAN-SERVERS vni 50001
!
router bgp 65011
   vrf VRF-VLAN-SERVERS
      rd 1:50001
      route-target import evpn 50001:50001
      route-target export evpn 50001:50001
      redistribute connected
```

**Check:** `show ip route vrf VRF-VLAN-SERVERS` on `LEAF1` shows `192.168.40.0/24` via VTEP `10.0.0.20`, VNI 50001. At this stage, the two VRFs do not reach each other.

## 6. Leak the routes between the VRFs

### 6.1 Import the route target of the other VRF

On both leaves:

```text
router bgp 65011
   vrf VRF-VLAN-SERVERS
      route-target import evpn 50002:50002
```

On `LEAF2`, for the other direction:

```text
router bgp 65012
   vrf VRF-VLAN-SECU
      route-target import evpn 50001:50001
```

### 6.2 Control the exported subnets

On `LEAF2`:

```text
ip prefix-list LEAKING-SECU seq 10 permit 192.168.20.0/24
ip prefix-list LEAKING-SERVERS seq 10 permit 192.168.10.0/24
ip prefix-list LEAKING-SERVERS seq 20 permit 192.168.40.0/24
!
route-map EXPORT-SECU permit 10
   match ip address prefix-list LEAKING-SECU
!
route-map EXPORT-SERVEURS permit 10
   match ip address prefix-list LEAKING-SERVERS
!
router bgp 65012
   vrf VRF-VLAN-SECU
      route-target export evpn route-map EXPORT-SECU
   !
   vrf VRF-VLAN-SERVERS
      route-target export evpn route-map EXPORT-SERVEURS
```

Every subnet of the VRF must be in the list. Without its line, `192.168.40.0/24` is not exported at all, and `HOST1` cannot reach `HOST4` until `HOST4` has sent some traffic.

**Check:** on `LEAF2`, `show ip route vrf VRF-VLAN-SECU` shows the two subnets of the other VRF as `B L`.

## 7. Test

All hosts ping each other, including `HOST1` to `HOST3`, which are in different VRFs.

Save with `write memory` on the three switches.
