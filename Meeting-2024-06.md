# Gluon Meetup 2024-06

10.12.2024 - 20:00 CET - mumble.freifunk.net


Notes from Last Meetup: [Meeting-2024-05](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2024-05)

## Attendees
- [ :bust_in_silhouette: neocturne]
- [ :bust_in_silhouette: tom]
- [ :bust_in_silhouette: T_X]
- [ :bust_in_silhouette: djfe]
- [ :bust_in_silhouette: maurerle]

## Topics
Please always note your name next to your topic

- [ :bust_in_silhouette: tom] next major gluon release with OpenWrt 24.10
    - ipq40xx regression: Ethernet MAC address assignment (fixed in latest 24.10? [ :bust_in_silhouette: neocturne])
    - [ :bust_in_silhouette: neocturne]: We should not release Gluon so soon after the OpenWrt merge -> no release this year
- [ :bust_in_silhouette: T_X] batman-adv and brmldproxy status/progress
    - Grundrauschen reductions in progress
        - reduced ARP -> DAT patches, applied at FFHL, first batman-adv upstream reviews
        - patches to reduce OGM size regression introduced with compat 15
    - brmldproxy: going to restructure to avoid the batman-adv mld-routers-only patch for now, batman-adv upstream didn't seem that happy as the patch is quite Gluon specific for now
- [ :bust_in_silhouette: T_X] batman-adv update for v2021.1.x
    - not in the freifunk-gluon/gluon repo
    - discussed: in the community repo? tendency to not add that there either, maybe an addition to the community repos rules would be nice/needed
- [ :bust_in_silhouette: tom] 38C3 Meetup
    - Who's attending:
        - [ :bust_in_silhouette: tom]
        - [ :bust_in_silhouette: T_X]
        - you?
- [ :bust_in_silhouette: tom] nftables
    - only as a reminder/question if someone has plans. Because we should probably at some point really do something about it ...
        - after the upcoming major Release could be a good time to start something
- [ :bust_in_silhouette: tom] Mediatek instabilities [#3154](https://github.com/freifunk-gluon/gluon/issues/3154)
    - [ :bust_in_silhouette: djfe] has issues in their community, in busy setups
- [ :bust_in_silhouette: T_X] Gluon-Census PRs?
    - currently no one is really reviewing, however [ :bust_in_silhouette: tom] can update the backend once PRs were merged
- [ :bust_in_silhouette: djfe] UBNT Flash-Unlock
    - https://github.com/freifunk-gluon/gluon/pull/3141
- PR Review