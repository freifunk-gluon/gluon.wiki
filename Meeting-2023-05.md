# Gluon Meetup 2023-05

10.10.2023 - 20:00 CEST - mumble.freifunk.net

Notes from Last Meetup: [Meeting-2023-04](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2023-04)

## Attendees
- [ :bust_in_silhouette: neocturne]
- [ :bust_in_silhouette: rotanid]
- [ :bust_in_silhouette: djfe]
- [ :bust_in_silhouette: tomh]
- [ :bust_in_silhouette: T_X]
- [ :bust_in_silhouette: mkg2001]

## Topics
Please always note your name next to your topic

- [ :bust_in_silhouette: tomh] enforce 2FA for Gluon Org
    - currently 3 Owners without 2FA
    - [ :bust_in_silhouette: rotanid] an E-Mail will be send with the proposal to enable 2FA
    - GitHub is going to enforce 2FA anyways till the end of 2023
- [ :bust_in_silhouette: tomh] Future of Tunneldigger
    - Are there any Advantages over fastd with null@l2tp?
        - not that the people present are aware
    - There were two quite significant issues with tunneldigger in v2023.1. Seems like nobody tests it?
        - core features of Gluon should be kinda tested and maintained
    - Migration for existing installations might not be easy, idk?
    - But maybe at least mark it as deprecated in favour of fastd with null@l2tp?

    => deprecate it with v2023.2 in docs+Release Notes and recomend fastd with null@l2tp as the stable alternative with IPv6 Support  
    => remove it from the gluon core with v2024.1  
    => community-packages, but that also needs someone willing to maintain it
- [ :bust_in_silhouette: tomh] The [Commandline-administration](https://github.com/freifunk-gluon/gluon/wiki/Commandline-administration) in our Wiki is in parts quite outdated
- [ :bust_in_silhouette: tomh] Gluon v2023.1.1 ([#3005](https://github.com/freifunk-gluon/gluon/pull/3005))
    - [ :bust_in_silhouette: neocturne] will create an release
- [ :bust_in_silhouette: tomh] Gluon v2023.2
    - biggest Change is OpenWrt 23.05 instead of 22.03
        - OpenWrt Release 23.05 is probably going to happen soon
    - anything major left?
    - what are minor things that should still happen?
    - [Milestone](https://github.com/freifunk-gluon/gluon/milestone/23) was filled
- [ :bust_in_silhouette: djfe] State of dropping all device nodes from /etc/config/network
    - [Linksys MR8300](https://github.com/freifunk-gluon/gluon/pull/2769#issuecomment-1734899336) is missing original MACs for most DSA ports, specifically WAN since upgrading master to OpenWrt 23
- [ :bust_in_silhouette: T_X] gluon-mesh-batman-adv-brmldproxy ([#2995](https://github.com/freifunk-gluon/gluon/pull/2995))
- [ :bust_in_silhouette: rotanid] uralt-"Bugs" ausmisten? z.B. 94,1754,1761
- [ :bust_in_silhouette: tomh] EOL 2022.1.x? 
    - 2023-08-10 will be set