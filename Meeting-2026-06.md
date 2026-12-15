# Gluon Meetup 2026-06

15.12.2026 - 20:00 CET - mumble.freifunk.net

Notes from Last Meetup: [Meeting-2026-05](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2026-05)

## Attendees
- [ :bust_in_silhouette: maurele]
- [ :bust_in_silhouette: tomh]
- [ :bust_in_silhouette: Emil]
- [ :bust_in_silhouette: marcel-ffen]
- [ :bust_in_silhouette: neocturne]
- [ :bust_in_silhouette: T_X]

## Topics

- [ :bust_in_silhouette: rotanid] community-packages which rely on a *forked* Gluon version. shouldn't everything in the freifunk-gluon org be related to "official" Gluon branches?
    - Currently no objection, as long as a packages's README clarifies the Gluon fork it is running on (like for Parker). And as long as it's temporary / as long as upstreaming is WiP
- [ :bust_in_silhouette: Tom] Gluon v2026.1
    - we have an RC
        - it's currently running on around [65 devices](https://gluon-census.freifunk.net/d/ddfnn7w5h4ar5sb/gluon-census3a-dashboard?from=now-10d&to=now&timezone=browser&var-community=$__all&var-version_major=v2026.1&var-version=$__all&var-models=$__all&var-alien_os=$__all&var-Filters=&refresh=15m&dtab=Per-Version)
        - the [v2026.1.x](https://github.com/freifunk-gluon/gluon/tree/v2026.1.x) release branch wasn't touched since then
        - [ :bust_in_silhouette: tom] i am sure there have been multiple relevant CVE since then
    - Milestone: https://github.com/freifunk-gluon/gluon/milestone/25
    - v2026.1.x to be merged back into main, new release branch based on main
    - Remaining blockers to be fixed
        - https://github.com/freifunk-gluon/gluon/pull/3897
        - M30/M60 issue will be added to known issue
        - https://github.com/openwrt/openwrt/pull/27559 will be backported to gluon
- AI usage discussion:
    - people should see a shortened user provided description of PRs and comments
    - https://simonwillison.net/2026/Nov/9/details-summary/
    - reading AI texts takes away a lot of the fun
- [ :bust_in_silhouette: Tom] [OpenWrt: Changes to the Security Support Policy](https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000091.html)
    - we currenlty only have a RC based on 25.12
    - 25.12 will be EoL once the next release is there
    - no support overlap
    - current openwrt main builds fine, so hopefully a v2027.1 based on OpenWrt 27.XX won't be that much of a problem
- [ :bust_in_silhouette: maurerle] input wanted on https://github.com/freifunk-gluon/gluon/pull/3880
- [ :bust_in_silhouette: maurerle] input wanted on https://github.com/freifunk-gluon/packages/pull/294
- [ :bust_in_silhouette: Tom] "[GitHub Support can increase job concurrency limits for GitHub Actions. To request an increase, submit a support ticket](https://docs.github.com/en/actions/reference/limits#job-concurrency-limits-for-github-hosted-runners)"
    - maurerle or neocturne will take care of it
- [ :bust_in_silhouette: maurerle] pull_request_target
    - "GitHub restricts `pull_request_target` on public repositories by default. To allow the event trigger, configure an Actions policy. Learn more: https://gh.io/securely-using-pull_request_target#default-policy-for-pull_request_target"
    - https://github.com/freifunk-gluon/gluon/actions/runs/49629958821
