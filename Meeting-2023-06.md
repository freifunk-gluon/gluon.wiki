# Gluon Meetup 2023-06

12.12.2023 - 20:00 CET - mumble.freifunk.net

Notes from Last Meetup: [Meeting-2023-05](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2023-05)

## Attendees
- [ :bust_in_silhouette: neocturne]
- [ :bust_in_silhouette: djfe]
- [ :bust_in_silhouette: Roland]
- [ :bust_in_silhouette: T_X]
- [ :bust_in_silhouette: tom]
- [ :bust_in_silhouette: blocktrron]
- [ :bust_in_silhouette: mkg20001]
- [ :bust_in_silhouette: fwr]
- [ :bust_in_silhouette: Stefan_FFAC]

## Topics

- [ :bust_in_silhouette: Tom] Gluon v2023.2
    - based on OpenWrt 23.05
    - Milestone: https://github.com/freifunk-gluon/gluon/milestone/23
    - [👤 skorpy] started the Release Notes, Feedback has been given: [#3068](https://github.com/freifunk-gluon/gluon/pull/3068)
- [ :bust_in_silhouette: skorpy] (probably not there) Who is @37c3
    - Separate Gluon and OpenWrt Meetups are planned
    - Mark your attendance here while its hot
    	- [ :bust_in_silhouette: blocktrron]
- [ :bust_in_silhouette: blocktrron] Site Selection
	- Take a look at it :)
	- https://github.com/freifunk-gluon/gluon/pull/3054
- [ :bust_in_silhouette: blocktrron] Babel
	- When can we get rid of it?
	- Does it work? Nobody knows.
	- [ :bust_in_silhouette: blocktrron] I will create a PR for removing Babel
- [ :bust_in_silhouette: blocktrron] Tunneldigger Drop
	- We already mentioned we are going to drop it in the next release after v2023.2
		- Move to community packages
	- [ :bust_in_silhouette: tom] Will create a PR to merge after v2023.2 is released
- [ :bust_in_silhouette: T_X] Raspberry Pi 4 PR
	- https://github.com/freifunk-gluon/gluon/pull/3061
	- Decision: Fix in libplatforminfo first and merge PR afterwards as broken

## Results
- [ :bust_in_silhouette: neocturne] Raspberry Pi
    - noticed that device name fix has been broken for a few releases due to a name change of the target(s)
    https://github.com/freifunk-gluon/gluon/issues/3099