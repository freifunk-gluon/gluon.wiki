This roadmap is not set in stone - we may always decide to defer a problematic feature to a later release, or bring something forward if we are provided with patches. It is supposed to give an overview and a basis for discussions of the future development of Gluon.

## 2018.1
- [x] VXLANs for Mesh-on-WAN/LAN<br />Encapsulate mesh traffic on LAN/WAN into VXLAN with VXLAN IDs that are unique per mesh domain, thereby preventing the bridging of multiple domains.
- [x] Rewrite autoupdater in C
- [x] Multidomain Support<br />Support multiple distinct mesh domains in a single firmware image.

## next
- [ ] based on OpenWrt 18.06
- [ ] Experimental support for the Babel routing protocol with l3roamd
- [ ] Outdoor Mode<br />Enable the use of client accessible WiFi on 5 GHz outdoor channels that require DFS/TPC, with the limitation that WiFI mesh will be disabled, because it would require a stable channel configuration.

## Future
- [ ] Mesh-independent autoupdater
- [ ] New respondd protocol (based on [CoAP](https://en.wikipedia.org/wiki/Constrained_Application_Protocol)?)
- [ ] Support for [NetJSON](http://netjson.org/)
- [ ] New network setup based on network namespaces (for better separation of mesh and WAN on the nodes)
  - Issues we hope to solve by using network namespaces: https://github.com/freifunk-gluon/gluon/milestones/network-rewrite
- [ ] Integration of a new configuration system more suitable for Gluon than UCI (NeoRaider's GSoC project)
