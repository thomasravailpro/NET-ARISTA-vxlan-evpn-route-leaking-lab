# Arista VXLAN EVPN Route Leaking Lab

Two VRFs that reach each other **without a firewall or an external router**, on Arista vEOS-lab in Cisco Modeling Labs (CML).

Each VRF imports the EVPN route target of the other. A prefix list decides which subnets each VRF exports.

![Lab topology](docs/images/topology.svg)

## Features

- eBGP underlay and eBGP EVPN overlay, one AS per switch
- L2VNI: VLAN 10 extended between the two leaves
- L3VNI: one per VRF, with an anycast gateway on VLAN 10
- Route leaking between the VRFs, with crossed route targets
- Export control with a route map and a prefix list

## Documentation

| Page | Content |
|---|---|
| [Architecture](docs/architecture.md) | Design choices, L2VNI and L3VNI, how the leaking works |
| [IP plan](docs/ip-plan.md) | Addresses, AS numbers, VNIs, RDs and RTs |
| [Build guide](docs/build-guide.md) | Step-by-step build, with checks |
| [Validation](docs/validation.md) | Outputs from the running lab |
| [Configurations](configs/) | The three switches |

Built on CML 2.10 with EOS 4.33.1.1F. The [CML topology](topology/route-leaking-lab.yaml) is included, the Arista image is not. This is a learning lab: single spine, no BGP authentication, and no filtering of the traffic between the two VRFs.
