# Gluon Meetup 2025-06

probably out of rhythm at 18.11.2025 - 20:00 CET - mumble.freifunk.net


Notes from Last Meetup: [Meeting-2025-05](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2025-05)

## Attendees
- [ :bust_in_silhouette: maurerle ]
- [ :bust_in_silhouette: neocturne ]
- [ :bust_in_silhouette: tomh ]
- [ :bust_in_silhouette: rotanid ]
- [ :bust_in_silhouette: T_X ]
- [ :bust_in_silhouette: Djfe ]


## Topics
Please always note your name next to your topic

- [ :bust_in_silhouette: neocturne ] Release blocker: x86 Ethernet interface order (Issue [#3576](https://github.com/freifunk-gluon/gluon/issues/3576))
    - Proposed PR: https://github.com/freifunk-gluon/gluon/pull/3612
    - PR will be extended with migration for VLAN interfaces
    - Approach is accepted
- [ :bust_in_silhouette: neocturne ] Release blocker: Setup mode dropbear fix (PR [#3593](https://github.com/freifunk-gluon/gluon/pull/3593))
    - maybe T_X can do the review
- [ :bust_in_silhouette: neocturne ] Release blocker: Uplink IPv6 DNS (also IPv4 for parker) (Issue [#3613](https://github.com/freifunk-gluon/gluon/issues/3613))
    - we try to implement a workaround to fix this (e.g. --enable-ubus=gluon-wan-dnsmasq)
    - the VRF implementation sounds promising, but won't be merged into the next release as it requires lots of testing still
- [ :bust_in_silhouette: maurerle ] various device PRs are ready and could be merged
    - https://github.com/freifunk-gluon/gluon/pull/3615 - merged by rotanid
    - https://github.com/freifunk-gluon/gluon/pull/3600 - merged by rotanid

- [ :bust_in_silhouette: rotanid ] various PRs/Issues might need attention (and not much of it)
    - https://github.com/freifunk-gluon/gluon/pull/3601 - too complex for the moment
    - https://github.com/freifunk-gluon/gluon/pull/3531 - answered the contributor
    - https://github.com/freifunk-gluon/gluon/issues/3599 - closed
    - https://github.com/freifunk-gluon/gluon/issues/3608 - answered

- [ :bust_in_silhouette: maurerle ] https://github.com/freifunk-gluon/gluon/pull/3610
    - useful patch for mt76 (wifi6) devices, makes sense to have it in the release, but not required
- [ :bust_in_silhouette: maurerle ] https://github.com/freifunk-gluon/gluon/pull/2778
    - network-triggered activation is already in community-packages. Do we want it upstream..?
    - we would like to have it upstream, but it still requires work
- [ :bust_in_silhouette: maurerle ] https://github.com/freifunk-gluon/gluon/pull/3358
    - maybe switch back to https://github.com/freifunk-gluon/gluon/pull/3143
    - maintaining this information once in gluon seems more feasible