# Gluon Meetup 2025-04

12.08.2025 - 20:00 CEST - mumble.freifunk.net


Notes from Last Meetup: [Meeting-2025-03](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2025-03)

## Attendees
- [ :bust_in_silhouette: aiyion]
- [ :bust_in_silhouette: benzea]
- [ :bust_in_silhouette: djfe]
- [ :bust_in_silhouette: fmaurer]
- [ :bust_in_silhouette: neocturne]
- [ :bust_in_silhouette: T_X]
- [ :bust_in_silhouette: tom]

## Topics
Please always note your name next to your topic

- [ :bust_in_silhouette: T_X] Gluon Census Exporter, domain counts: https://github.com/freifunk-gluon/census-exporter/pull/47
    - maintenance / hosting / deployment status of Gluon Census unclear -> maybe needs communication with Freifunk Darmstadt?
    - idea: subdomain gluon-census.freifunk.net
    - **TODO** [ :bust_in_silhouette: aiyion] ask 1977er whether we'd/he'd like to host this
- [ :bust_in_silhouette: T_X] brmldproxy: https://github.com/freifunk-gluon/gluon/pull/2995
    - no objections, two suggestions
    - desire for a documentation of the goal of the package
    - **TODO** [ :bust_in_silhouette: T_X] ^
- [ :bust_in_silhouette: aiyion] parker
    - https://freifunk-parker.readthedocs.io/en/latest/
    - aiyion visited ffbs a few weeks ago
    - the goal is to integrate parker into gluon
    - parker is allowed to be incomplete in gluon for at least one year.
    - after that we'll reevaluate whether there's enough progress to keep the effort ongoing
    - PRs are marked with a [parker label](https://github.com/freifunk-gluon/gluon/pulls?q=label%3A%223.+topic%3A+parker%22)
- gluon-mesh-olsrd: currently no users or maintainers, longterm unclear?
    - Known implementation issues
    - Code will be preserved as experimental for now
    - maybe some interest from OpenNet Rostock
- [ :bust_in_silhouette: aiyion] uradvd https://github.com/freifunk-gluon/uradvd/pull/2
    - two thirds done, one third missing
    - **TODO** [ :bust_in_silhouette: neocturne] reviews this again, conceptually fine
- [ :bust_in_silhouette: aiyion] https://github.com/freifunk-gluon/gluon/issues/3482
    - we're currently waiting for [ :bust_in_silhouette: nbd]'s feedback
    - [ :bust_in_silhouette: neocturne]'s PR is a viable fix but potentially racy
    - [ :bust_in_silhouette: aiyion] develops a package which could make the devices resilient against such racyness and in turn could get rid of the *blocker* classification for us. Upstreaming starts on 25th of August 
- [ :bust_in_silhouette: fmaurer] triband
    - https://github.com/freifunk-gluon/gluon/pull/3357
    - draft for moving uci wireless config to gluon: https://github.com/freifunk-gluon/gluon/issues/3550#issuecomment-3157924408
- [ :bust_in_silhouette: fmaurer] ath10k fix for issues high load on disconnect of clients
    - https://patchwork.kernel.org/project/linux-wireless/patch/20250806070005.1429-1-hujy652@gmail.com/
    - maybe interesting for other communities as well