# Gluon Meetup 2026-01

10.02.2026 - 20:00 CET - mumble.freifunk.net


Notes from Last Meetup: [Meeting-2025-07](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2025-07)

## Attendees
- [ :bust_in_silhouette: alladin]
- [ :bust_in_silhouette: djfe]
- [ :bust_in_silhouette: kevinq]
- [ :bust_in_silhouette: neocturne]
- [ :bust_in_silhouette: tomh]
- [ :bust_in_silhouette: trix]
- [ :bust_in_silhouette: rotanid]

## Topics
Please always note your name next to your topic

- [ :bust_in_silhouette: Tom] short introduction round
- [ :bust_in_silhouette: Tom] how about gluon-census.freifunk.net?
    - currently at https://gluon-census.ffrn.de/ (IPv6 only)
        - Grafana Auth via GitHub possible
        - nixos config https://github.com/gluon-census/nixos-config
    - if this is desired, were should it be hosted? (DSlite is probably fine, ~2 Cores, 2-4GB RAM, 25 GB SSD (probably not worth keeping much historic data especially since queries over rather short time ranges are already quite expensive)
    - It's okay to do it and if a community want's to provide a VM that would be great.
- [ :bust_in_silhouette: Tom] Gluon v2025.1.1
    - [ :bust_in_silhouette: Tom] i think having a release with [#3685](https://github.com/freifunk-gluon/gluon/pull/3685) is rather important
    - There are also [a couple](https://github.com/freifunk-gluon/gluon/compare/v2025.1...v2025.1.x) other commits
        - devices!
    - a couple of additional backports are going to happen (or already have happened) and then it's a question of writing the Release Notes
    - [ :bust_in_silhouette: djfe] will make a PR to update the Known Issues for v2025.1
- [ :bust_in_silhouette: neocturne] OpenWrt 25.12
    - Switch Gluon main when? 
    - [ :bust_in_silhouette: neocturne] will bump/rebase next
    - switch on main will happen once `next` looks good but unlikely it's tommorrow
- discussion about building gluon and how to find errors
    - build tree possible
    - search for "error " with space helps a lot
    - We've got a Wiki Entry: https://github.com/freifunk-gluon/gluon/wiki/Troubleshooting/a98b6b9f11938169f2b242abd5a9fab847e286f0
- [ :bust_in_silhouette: rotanid] PRs waiting for review
    - https://github.com/freifunk-gluon/gluon/pulls?q=is%3Aopen+is%3Apr+label%3A%222.+status%3A+waiting-on-review%22
- [ :bust_in_silhouette: maurerle] ath9 fix now available: https://github.com/freifunk-gluon/gluon/issues/3660
    - difficult to find testers, the patch is going to be part of v2025.1.1
- [ :bust_in_silhouette: rotanid] first eval of issue necessary
    https://github.com/freifunk-gluon/gluon/issues/3655 (was closed)
- [ :bust_in_silhouette: multiple] discussion about meeting policy
    - future gluon meetups are having working good mic setup mandatory, listening is ok but chat as an audio replacement is not?
    - The meetups are specifially meant to talk to one another. Using the chat for short messages or links is of course okay, but full conversations shouldn't happen elsewhere (IRC/Matrix/GitHub Issues).
