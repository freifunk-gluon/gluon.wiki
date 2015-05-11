

- DHCP on nodes
- DNS on nodes
- layer3 routing between nodes


IPv6 Anycast Gateway
--------------------

- [ ] run gluon-radvd on local-node, announce off-link prefix, announce default gateway
- [ ] prevent routes from gluon-radvd reaching the nodes routing table yet allow SLAAC
- [ ] receive default routes using ripng