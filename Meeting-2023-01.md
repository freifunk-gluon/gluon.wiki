# Gluon Meetup 2023-01

15.02.2023 - 20:00 CEST - [meet.ffmuc.net/gluon-meetup](https://meet.ffmuc.net/gluon-meetup)

Notes from Last Meetup: [Meeting-2022-06](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2022-06)

## Attendees

- [ :bust_in_silhouette: aiyion] (ffh)
- [ :bust_in_silhouette: lemoer] (ffh)
- [ :bust_in_silhouette: tomh]
- [ :bust_in_silhouette: rotanid]
- [ :bust_in_silhouette: mkg20001] (ffgraz)
- [ :bust_in_silhouette: NeoRaider]
- [ :bust_in_silhouette: stargieg] (ffberlin)

## Topics

- [ :bust_in_silhouette: lemoer] Reviewing the Roadmap.
- [ :bust_in_silhouette: rotanid] 2022.1.x regressions
    - can we do better in the future? how?
    - looking into the specific bugs 
    - (maybe also closed ones?)
    - https://github.com/freifunk-gluon/gluon/issues?q=is%3Aissue+is%3Aopen+label%3A%220.+type%3A+regression%22
- [ :bust_in_silhouette: mkg20001] olsr2 pr is waiting for merge
maybe discussing some open PRs? we did this in the past
- [ :bust_in_silhouette: lemoer] How can we get forward with [#2688 [Config-Mode UI for Interface Role Assignment (v2)]](https://github.com/freifunk-gluon/gluon/pull/2688)?
- [ :bust_in_silhouette: NeoRaider] [#2778 [gluon-setup-mode: allow network-triggered activation](https://github.com/freifunk-gluon/gluon/pull/2778)
- [ :bust_in_silhouette: aiyion] short review of open PRs

## Roadmap

- Roadmap was discussed and updated.

## Regressions

[List can be found here](https://github.com/freifunk-gluon/gluon/issues?q=is%3Aissue+is%3Aopen+label%3A%220.+type%3A+regression%22)

Especially three regressions are new:
- [#2692 [ipq40xx: issue with WiFi Mesh since v2022.1.x]](https://github.com/freifunk-gluon/gluon/issues/2692)
    - This issue was discussed.
    - Short term plan:
        - Use ath-10k mainline until the problem is resolved.
        - [ :bust_in_silhouette: lemoer] will continue to bisect the issue.
        - [ :bust_in_silhouette: blocktrron] is not here, but might have an oppinion here. We will open a PR for the change, and assign it to him. 
    - Long term plan:
        - We want to use ath-10k-ct, since there is generally better support from bengeear than from QCA.
        - [ :bust_in_silhouette: lemoer] will continue to bisect the issue.
- [#2784](https://github.com/freifunk-gluon/gluon/issues/2784)
    - There seems to be a workaround, that is not directly a causality.
    - Short term plan:
        - Use the dirty hack CONFIG_AIO=y in targets/ath79-generic.
        - Somebody will create a PR for this.
    - Long term plan:
        - ? find dirty bug in openwrt ?
- [#2779](https://github.com/freifunk-gluon/gluon/issues/2779)
    - Maybe [get_wlan_mac()](https://github.com/freifunk-gluon/gluon/blob/c0d27c11068b9695e768df03dad9d13368523bf6/package/gluon-core/luasrc/usr/lib/lua/gluon/wireless.lua#L95-L102) fails?
    - Maybe [configure_mesh()](https://github.com/freifunk-gluon/gluon/blob/master/package/gluon-core/luasrc/lib/gluon/upgrade/200-wireless#L116) is not run at all?
    - [ :bust_in_silhouette: rotanid] will try to debug this issue (when he has time). Others are welcome to debug this aswell. 

Question:
- Should we write a mail to warn communites about the regressions in this release?
    - Sounds like a good idea.
    - [ :bust_in_silhouette: rotanid] will write this mail (if he has time). If he has no time till Friday evening, then [ :bust_in_silhouette: tomh] will write this mail.

We plan to do a bugfix release 2022.1.3:
- This release should only contain the hotfixes.
- [-> Link to Milestone](https://github.com/freifunk-gluon/gluon/issues?q=is%3Aopen+is%3Aissue+milestone%3A2022.1.3).
- Issues will be removed from the milestone once the hotfix is merged. The issue itself will remain open until the problem is actually solved.

## OLSR v2 is waiting for merge

- [-> Link to the PR (#2535)](https://github.com/freifunk-gluon/gluon/pull/2535)
- It (only) meshes.
- Some upstream patches for openwrt/routing are pending: [here](https://github.com/openwrt/routing/pulls/stargieg) and [here](https://github.com/openwrt/routing/pulls/mkg20001).
- The PR has been reviewed by [ :bust_in_silhouette: T_X] and [ :bust_in_silhouette: Klaus_Dieter].
- This PR is a good first step.
- Let's merge it. [ :bust_in_silhouette: Aiyion] will merge it tomorrow.

## How can we get forward with #2688?

- [Config-Mode UI for Interface Role Assignment (v2)](https://github.com/freifunk-gluon/gluon/pull/2688)?
- It needs a proper review.
- [ :bust_in_silhouette: lemoer] reports that a coworker of [ :bust_in_silhouette: T_X] wants to ask [ :bust_in_silhouette: T_X] for a review. [ :bust_in_silhouette: lemoer] will assign [ :bust_in_silhouette: T_X].

## gluon-setup-mode: allow network-triggered activation

- There is no other way to support the ZyXEL NWA55AXE.
    - The device has no reset button.
- There is no other modern outdoor device, that is currently purchasable.
- Implementation is:
    - During boot, the router looks for the reception of a magic packet. Then it boots to config mode.
- Original firmware handles this similar.
- Ideas to reduce the attack vector:
    - Trigger the config mode only an additional power cycle is after less than e.g. 3 min after boot.
    - Add a flag that the next reboot should not trigger the boot script "network-triggered activation". This could happen for scheduled reboots like an firmware upgrade done by the autoupdater.

## Short Review of Open PRs

- A review day is scheduled: 22.02.2023, 8pm.
- Two issues that [ :bust_in_silhouette: Aiyion] marked as controversial were discussed.