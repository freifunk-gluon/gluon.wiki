This roadmap is not set in stone - we may always decide to defer a problematic feature to a later release, or bring something forward if we are provided with patches. It is supposed to give an overview and a basis for discussions of the future development of Gluon.

## Gluon 2017.1
- [x] Decrease use of UCI for protocol-specific configuration
- [ ] Rewrite autoupdater in C
- [ ] Migrate to [LEDE](https://www.lede-project.org/) project (depending on LEDE release schedule)
- [ ] Experimental support for the Babel routing protocol with l3roamd
- [ ] VXLANs for Mesh-on-WAN/LAN

## Gluon 2017.2
- Integration of a new configuration system more suitable for Gluon than UCI (NeoRaider's GSoC project)
- Mesh-independent autoupdater
- New respondd protocol? (based on [CoAP](https://en.wikipedia.org/wiki/Constrained_Application_Protocol)?)
- Support for [NetJSON](http://netjson.org/)?
- New network setup based on network namespaces (for better separation of mesh and WAN on the nodes)
  - Issues we hope to solve by using network namespaces: https://github.com/freifunk-gluon/gluon/milestones/network-rewrite