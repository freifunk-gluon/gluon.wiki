# Gluon Meetup 2023-04

08.08.2023 - 20:00 CEST - mumble.freifunk.net

Notes from Last Meetup: [Meeting-2023-03](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2023-03)

## Attendees
- [ :bust_in_silhouette: mkg20001]
- [ :bust_in_silhouette: blocktrron]
- [ :bust_in_silhouette: djfe]
- [ :bust_in_silhouette: Neoraider]
- [ :bust_in_silhouette: tomh]
- [ :bust_in_silhouette: mrkskwsnck]

## Topics
Please always note your name next to your topic

- [ :bust_in_silhouette: blocktrron] Gluon v2023.1
	- [Release Notes](https://github.com/freifunk-gluon/gluon/pull/2928) are finished
	- Remaining [milestone issues](https://github.com/freifunk-gluon/gluon/milestone/19)
		- OPKG Keys: Any testers? Not critical
	- Release this week?
- [ :bust_in_silhouette: blocktrron] Gluon v2023.2
	- We've talked about releasing a OpenWrt 2023 based Gluon shortly after
	- Preparation is done in a PR
		- What is left to do?
	- Release @Camp?
	    - [ :bust_in_silhouette: tom] we'll probably want to have at least some time to merge a few new devices https://github.com/herbetom/gluon/compare/next-23.05...herbetom:gluon:next-23.05-new-device-support
	    - September/October is more realistic
- [ :bust_in_silhouette: blocktrron] Meetup @CCCamp23
	- Who will attend?
		- blocktrron
		- skorpy
		- neoraider?
- [ :bust_in_silhouette: mkg20001] thoughts about leaving fw3 behind
    - there is a large PR which tries to migrate to fw4: [#2783](https://github.com/freifunk-gluon/gluon/pull/2783)
    - it might be an option to use plain nftables without external tooling
        - would allow saving some space (-ucode, -nftables-json)
        - might be more stable (nftables directly vs fw4, what is more long lasting...) and wouldn't require indirection over uci
        - custom config via /etc/nftables.d would still be possible