11.10.2022 - 20:00 CEST - mumble.freifunk.net

Notes from last Meetup: [Meeting 2022-04](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2022-04)

## Attendees

- [👤 aiyion]
- [👤 benjamin]
- [👤 blocktrron]
- [👤 goligo]
- [👤 hexa]
- [👤 neoraider]
- [👤 rotanid]
- [👤 tomh]
- [👤 T_X]

## Topics
- [👤 tomh]: Retrospective on v2022.1
    - so far ~1200 Nodes https://stats.darmstadt.freifunk.net/d/CA5PRFmMz/gluon-census?orgId=1&refresh=15m&viewPanel=11
    - Loco M XW missed, won't start an update, PR available: [#2664](https://github.com/freifunk-gluon/gluon/pull/2664)
    - some reports about TP-Link WDR3600/WDR4300, but issue unclear, we need more information / serial output: [#3655](https://github.com/freifunk-gluon/gluon/issues/2655)
- [👤 blocktrron]: Discussion about the Release Process and how it could be improved
- [👤 blocktrron]: aiyion to the Gluon team
    - yes
- [👤 blocktrron]: Potential Gluon Meetup End of this year?
    - Location: Darmstadt
    - Time: End of this year (Potentially while CCCongress)
    - Interested:
        - blocktrron
        - tomh
        - aiyion
        - neoraider (?)
        - T_X (but will be either in Hamburg or Lübeck during Congress)
- [👤 mkg20001]: [OLSR2 PR](https://github.com/freifunk-gluon/gluon/pull/2535) and discussing olsr2 and olsr1 integration
    - would be nice to have an issue ticket to track next tasks/todos?
- [👤 aiyion]: RFC regarding gluon support for L2(+) (Switchtes) devices
    - no special marker in docs needed, communities will know the capabilities of the switches
- [👤 T_X]: gluon-statistics-mcast / bpfcountd ([#2367](https://github.com/freifunk-gluon/gluon/pull/2367) + [packages/#256](https://github.com/freifunk-gluon/packages/pull/256))
    - obtaining more protocol overhead details, continuation from meeting 
    - [2022-02](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2022-02), found a way to reduce memory usage, what next?
    - bpfcountd to OpenWrt packages
    - libpcap patch to OpenWrt
        - potentially keep 22.03 backport
- [👤 T_X]: batman-adv: backport routeable mcast address support ([#2615](https://github.com/freifunk-gluon/gluon/pull/2615))
    - no urgent need, rebasing it to OpenWrt 22.03 updates might be painful -> instead people can use Gluon next, where this should work already
- [👤 blocktrron]: ipq40xx DSA migration
    - https://github.com/openwrt/openwrt/blob/master/target/linux/ipq40xx/image/generic.mk
    - https://github.com/freifunk-gluon/gluon/issues/2666
- [👤 blocktrron]: firewall4 migration
    - should happen at some point, probably not too difficult and just needs migration of custom firewall files, also someone should look into the dependencies
- [👤 aiyion]: [gluon-mesh-vpn-key-translate (#2601)](https://github.com/freifunk-gluon/gluon/pull/2601)
    - squashed and rebased
- [👤 rotanid] : opkg signing key cleanup
    - we want to do it, issue created: https://github.com/freifunk-gluon/gluon/issues/2665
- [👤 rotanid] : wdr4900
    - some doc about the SPI driver missing, but isn't a blocker according to neoraider
    - blocktrron will merge it after a build test (&backport)