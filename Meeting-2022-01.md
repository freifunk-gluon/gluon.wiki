# Gluon Meetup 2022-01
> 08.02.2022 20:00 CET [https://meet.ffmuc.net/gluon-meetup](https://meet.ffmuc.net/gluon-meetup)


## Attendees

 - tomh
 - neoraider
 - hexa
 - lemoer
 - blocktrron
 - goligo (Freifunk München)
 - Aiyion
 - TheGoliath (Freifunk München)
 - Jeff (OpenWifi NYC)

## Topics 
 - Target migration
     - current state: [#2372](https://github.com/freifunk-gluon/gluon/pull/2372)
 - next release
     - Possibility to automatically migrate nedevices to stable / release with wireguard support?
 - Mailinglist with a better reputation
     - what do you mean by that?
     - matrix as maillist
         - vllt eine hackint bridge nutzen, sodass IRC Nutzer und Matrix Nutzer teilnehmen können
 - Reich-VM Image
 - Apple M1 Support
 - Wireguard mit VXLAN ;-) oder vxlan ohne crypto
     - Docs PR for WG support: [#2351](https://github.com/freifunk-gluon/gluon/pull/2351)
 - How to proceed with [#2186](https://github.com/freifunk-gluon/gluon/pull/2186)? - lemoer
   - It blocks [#2351](https://github.com/freifunk-gluon/gluon/pull/2351).
 - Backports zu v2021.1.x mergen? [#2390](https://github.com/freifunk-gluon/gluon/pull/2390) - lemoer
 - v2021.1 service release
     - Backports need to be merged first.
     - Afterwards, OpenWrt will be bumped.
     - Then testing.
     - Then release notes will be written.
 - usteer progress
     - The next-usteer branch in gluon is still existing and working.
     - Blocktrron is currently working towards full 5GHz support. Currently the "hearing map" is
not working with standard clients (that comply with regdom standards).
         - Clients are not allowed in 5 GHz to send packets without listening for beacons first.
     - IPhones are now working!
 - spurious perl build failures
     - upstream is not too responsive
     - track the minimal patch downstream instead
         - https://github.com/freifunk-gluon/gluon/pull/2392
 - tape support for backup
 - docker k8 support 
