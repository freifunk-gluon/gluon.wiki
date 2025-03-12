# Gluon Meetup 2025-01

10.03.2025 - 20:00 CET - mumble.freifunk.net

Notes from Last Meetup: [Meeting-2024-06](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2024-06)

## Attendees - Attempt #1 (11.02.2025 - 20:00 CET)
- [ :bust_in_silhouette: djfe ]
- [ :bust_in_silhouette: tomh ]
- [ :bust_in_silhouette: Klaus ]
- [ :bust_in_silhouette: T_X ]


## Attendees - Attempt #2 (10.03.2025 - 20:00 CET)

- [ :bust_in_silhouette: neocturne ]
- [ :bust_in_silhouette: ChristianMiddendorf ]
- [ :bust_in_silhouette: Djfe ]
- [ :bust_in_silhouette: Grische ]
- [ :bust_in_silhouette: shoragan ]
- [ :bust_in_silhouette: T_X ]
- [ :bust_in_silhouette: tom ]
- [ :bust_in_silhouette: maurerle ]
- [ :bust_in_silhouette: aiyionprime ]
- [ :bust_in_silhouette: rotanid ]


## Topics
Please always note your name next to your topic

- [ :bust_in_silhouette: tom ] Gluon 2025.1
  - [ :bust_in_silhouette: djfe ] Let's update the milestone label: https://github.com/freifunk-gluon/gluon/milestone/24
- [ :bust_in_silhouette: maurerle ] Triband radio https://github.com/freifunk-gluon/gluon/pull/3357 - ready from my side - would like to have a review?
- [ :bust_in_silhouette: maurerle ] how to proceed with gluon-parker https://github.com/ffbs/gluon-parker
  - RFC: roadmap towards 464 XLAT: https://github.com/freifunkMUC/dev-container-lab
  - Is there interest from gluon to get things like this upstreamed? Or should this live as a fork?
      - Sounds good. Nothing speaks against this (in principle). The devil lies in the details as always :)
      - Planning an in-person meeting within the next months
  - https://media.ccc.de/v/35c3oio-69-project-parker-klassisches-routing-fr-freifunk
  - Current project chat: https://chat.ffmuc.net/freifunk/channels/projekt---l3-routed-aps
  - DDHCPD was mentioned which tackled decentral IP address reservations:
      - https://media.ccc.de/v/35c3oio-15-distributed-dhcp
      - https://github.com/sargon/gluon-sargon/tree/master/ddhcpd
      - https://github.com/freifunk-gluon/community-packages/tree/master/ffgraz-ddhcpd
- [ :bust_in_silhouette: T_X ] merge ffhl-gluon-mesh-batman-adv-brmldproxy into community packages?
    - community-packages: https://github.com/freifunk-gluon/community-packages/pull/151
    - Gluon main: https://github.com/freifunk-gluon/gluon/pull/2995
    - what to do about differences in CI complaints in community packages vs. main?
        - inconsistencies are not desirable
        - shell="busybox" in .shellcheckrc might be a simple workaround for shebang issues:
          ```
          community-packages$ cat .shellcheckrc
          shell=busybox
          ```
            - But this requires a new(er) shellcheck release v0.10.0
        - Maybe we should stop ignoring SC2155 in gluon main: https://www.shellcheck.net/wiki/SC2155
        - https://github.com/freifunk-gluon/gluon/issues/3450 
- [ :bust_in_silhouette: tom ] [notice] it's possible that matrix-appservice-irc development will be be discontinued as early as [next Month](https://matrix.org/blog/2025/02/crossroads/#doing-less-to-do-better) which would mean that Hackint would discontinue it's Matrix-IRC Bridge.
- [ :bust_in_silhouette: T_X ] [Public Service Announcement] Wireless Community Weekend, 30.5.-1.6.2025 in Berlin: https://forum.freifunk.net/t/wireless-community-weekend-vom-30-5-1-6-2025-in-berlin/24351
- [ :bust_in_silhouette: rotanid ] Pull Request - look through