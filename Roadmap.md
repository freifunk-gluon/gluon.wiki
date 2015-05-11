Network Architecture Roadmap
============================

### DHCP on nodes

Nodes should respond to DHCP requests. See https://gist.github.com/tcatm/2dd0e6699f2a153505d0#file-ddhcpd-md

### DNS on nodes

### radvd on nodes, with default routes

Nodes should announce themself as default gateways so they can better decice where traffic should be routed.

### Layer3 Mesh

In order to
- layer3 routing between nodes

IPv6 Anycast Gateway
--------------------

- [ ] run gluon-radvd on local-node, announce off-link prefix, announce default gateway
- [ ] prevent routes from gluon-radvd reaching the nodes routing table yet allow SLAAC
- [ ] receive default routes using ripng