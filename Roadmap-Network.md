Network Architecture Roadmap
============================

This page is a currently loose collection of ideas that may be part of a new network architecture.
It needs some cleanup.

1. [ ] nodes do DHCP on their own
1. [ ] nodes become default gateway for v4
1. [ ] nodes become default gateway for v6
1. [ ] route IPv4 traffic in IPv6-only networks (XLAT)
1. [ ] anycast DNS, optionally terminated on node
1. [ ] transition to layer3 mesh
1. [ ] allow node to node VPN like mentioned in #378
1. [ ] implement nftables
1. [ ] implement network namespaces

IPv6 Anycast Gateway
--------------------

- [ ] run gluon-radvd on local-node, announce off-link prefix, announce default gateway
- [ ] prevent routes from gluon-radvd reaching the nodes routing table yet allow SLAAC
- [ ] receive default routes using ripng