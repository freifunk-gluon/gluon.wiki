# Gluon Meetup 2026-02

14.04.2026 - 20:00 CEST - mumble.freifunk.net


Notes from Last Meetup: [Meeting-2026-01](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2026-01)

## Attendees
- [ :bust_in_silhouette: neocturne]
- [ :bust_in_silhouette: Tom]
- [ :bust_in_silhouette: aiyion]
- [ :bust_in_silhouette: maurerle]
- [ :bust_in_silhouette: Trix]
- [ :bust_in_silhouette: T_X]
- [ :bust_in_silhouette: rotanid]
- [ :bust_in_silhouette: djfe]
- [ :bust_in_silhouette: grische]
## Topics
Please always note your name next to your topic

- [ :bust_in_silhouette: Tom] [gluon-census.freifunk.net](https://gluon-census.freifunk.net) is now live (IPv6 only)
- [ :bust_in_silhouette: Tom] I would appreciate spam deletion in #gluon:hackint.org
  - I can't ignore those users because then I can't delete their spam in other channels (I simply wouldn't see it)
  - missing moderator in IRC
      - moderators added
- [ :bust_in_silhouette: neocturne] should we migrate fully to Matrix?
    - some people (Trix, aiyion, rotanid) are mostly using IRC and would participate less
    - we stay on IRC/Matrix bridged for now
- [ :bust_in_silhouette: Tom] possibility of granting the [Triage Role](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization) to people?
  - stuff like backports happens via labels, it would be great if more people could apply them and do some other actions (reopen issues for example)
  - for reference: for [NixOS/nixpkgs](https://github.com/NixOS/nixpkgs/) there are currently 4227 people with that permission level (every person that maintains at least a single package which means they simply opened a PR and added themself).
    I'm not aware of abuse in that regard. At most accidentally applying the wrong label or stuff like that. But it's surprisingly limited)
  - no clear opinion has been formed about this topic after discussing it, necessity was questioned
- [ :bust_in_silhouette: Tom] Gluon v2025.1.1: https://github.com/freifunk-gluon/gluon/pull/3702
    - we will release gluon v2025.1.1 with the existing wr3000 issue as a "known issue"
    - maurerle updates the PR
- [ :bust_in_silhouette: T_X] Census Exporter PRs: https://github.com/freifunk-gluon/census-exporter/pulls/T-X
    - will be merged soon
- [ :bust_in_silhouette: T_X] Rules/guidelines for backports?
    - misunderstandings were cleared up, the existing rules still stand: we backport bug fixes and support for new devices but not new features
- [ :bust_in_silhouette: T_X] BATMAN V upstreaming, PR from Grische: https://github.com/freifunk-gluon/gluon/pull/3736
    - looks good, maybe reduce mesh-vpn throughput override from Gbit to 100MBit?
        - change has been dropped from PR, see https://github.com/freifunk-gluon/gluon/pull/3736#discussion_r3081877061
    - BATMAN_V uses link rate for routing decisions, not for shaping
    - documentation about current state, when is it useful, where are problems?
        - https://forum.freifunk.net/t/batman-v-warum/23641/14
        - https://forum.freifunk.net/t/erfahrungen-mit-batman-v/23396
    - open discussion about using underlying hardware for throughput override for vxLan and mesh-vpn in BATMAN_V
        - see https://github.com/freifunk-gluon/gluon/pull/3736#discussion_r3077887974 and following
    - Neocturne asked if fake-TQ is necessary. If this was only introduced for downstream packages, those should be fixed first and fake-TQ should be dropped from the PR.
        - Grische will investigate
- [ :bust_in_silhouette: maurerle] WiFi7: https://github.com/freifunk-gluon/gluon/pull/3733
- [ :bust_in_silhouette: maurerle] v2026.1.x: discuss roadmap
    - General Plan: test with a couple more targets and then the bump to openwrt-25.12 should happen fairly soon if no blocker arrises
    - it would be good if someone takes a look at Kernel Options and whether the presumably unavoidable size increase can be kept somewhat in check by removing unnecessary things