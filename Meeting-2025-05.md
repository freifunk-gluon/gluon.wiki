# Gluon Meetup 2025-05

14.10.2025 - 20:00 CEST - mumble.freifunk.net


Notes from Last Meetup: [Meeting-2025-04](https://github.com/freifunk-gluon/gluon/wiki/Meeting-2025-04)

## Attendees
- [ :bust_in_silhouette: aiyion] until 21:05
- [ :bust_in_silhouette: benzea]
- [ :bust_in_silhouette: djfe]
- [ :bust_in_silhouette: Konrad]
- [ :bust_in_silhouette: maurerle]
- [ :bust_in_silhouette: neocturne]
- [ :bust_in_silhouette: rotanid]
- [ :bust_in_silhouette: tomh]
- [ :bust_in_silhouette: paul]
- [ :bust_in_silhouette: tobi]
- [ :bust_in_silhouette: T-X]


## Topics
Please always note your name next to your topic

- [ :bust_in_silhouette: T_X, Paul] Gluon mailing list gluon@luebeck.freifunk.net
    - hat 226 subscriber
    - "Wird die Mailingliste noch benötigt?"
    - Das Choatikum hat durch Spam auf der Mailingliste eine Abuse-Meldung des Hosters/über den Hoster erhalten
    - Aktuell steht die Mailingliste auf Subscriber-only
    - IRC/Matrix ist der aktivere Kommunikationskanal
    - Auf der Mailingliste wurden jahrelang nur Einladungen versendet
    - currently 226 subscribers
- [ :bust_in_silhouette: T_X] [brmldproxy PR](https://github.com/freifunk-gluon/gluon/pull/2995)
    - neocturne guckt da gleich nochmal drüber
    - code hat sich seit dem letzten Treffen weiter bewegt
- [ :bust_in_silhouette: Konrad] Idea / proposal for Gluon testing under heavy WLAN load
    - Backnang hat ein regelmäßiges Straßenfest
    - Spitzenlasten 300 Clients pro Node
    - Router (z.B. Ubiquiti AC Mesh) stürzen ab z.B. 100 Clients ab.
    - Idee aus Diskussion mit blocktrron
        - Hochlast WLAN Tests mit seriellem Log-Output
    - [ :bust_in_silhouette: djfe] Konkretes Problem wird vermutlich durch fehlendes flush sta queue in ath10k ausgelöst. Besteht aufgrund von Backports seit Firmare Gluon v2023.1 Releases nach 2023 Q2
    - Es wird auf OpenWrt Ebene upstream an einer Testumgebung gearbeitet. Es wird empfohlen, sich an diese Bewegung dranzuhängen:
    - [ :bust_in_silhouette: aiyion] empfiehlt [OpenWrt Testumgebung](https://github.com/aparcar/openwrt-tests)
        - keine Einwände
    - Logdaten könnte man auch ohne serielle Schnittstelle über Softreboots hinweg erhalten mittels ramoops pstore.
    - [ :bust_in_silhouette: Konrad] erstellt ein Issue
- [ :bust_in_silhouette: tomh] [(re)add previously readonly ubiquiti airmax #3141](https://github.com/freifunk-gluon/gluon/pull/3141)
    - from my side finished
    - djfe is working on the nanostation xw and is going to reply till 2025-10-16 with an update regarding the ath79 device
- [ :bust_in_silhouette: tomh] [gluon-firmware-selector](https://github.com/freifunk-darmstadt/gluon-firmware-selector/)
    - move it into freifunk-gluon?
    - haven't really spoken to FFDA about it yet
    - [ :bust_in_silhouette: aiyion] suggests once FFDA wants to transfer ownership we address this, not earlier
    - aiyion nimmt Kontakt zu FFDA auf, um in Erfahrung zu bringen, ob Interesse besteht manche Projekte weiter zu maintainen, oder ob Verantwortliche diese Verantwortung lieber abtreten möchten. Alternativ könnte gefragt werden, ob es Möglichkeiten gibt, externen Contributorn Rechte einzuräumen, um beim Maintainen zu unterstützen.
- [ :bust_in_silhouette: aiyion] suggests creating a wiki page on github for related software projects like the gluon firmware selector, gluon census, yanic, meshviewer - erledigt in https://github.com/freifunk-gluon/gluon/wiki/Community-Projects#freifunk-tech-stack
- [ :bust_in_silhouette: maurerle] triple radio
    - https://github.com/freifunk-gluon/gluon/pull/3563
    - hopefully finished soon
- [ :bust_in_silhouette: maurerle] mt76 - yet again
    - https://github.com/openwrt/mt76/issues/1009
    - problem on busy NWA55AXE
- [ :bust_in_silhouette: maurerle] wifi6 - mesh
    - https://github.com/freifunk-gluon/gluon/issues/2906
    - status von rnr überprüfen
- [ :bust_in_silhouette: djfe] Blocker: x86 has no defined order of ethernet ports
    - https://github.com/freifunk-gluon/gluon/issues/3576
    - do we want to change this upstream or downstream?
    - this is only an issue for setups where ethernet ports are provided by separate ethernet drivers
    - and where no dts is used
    - new infos after intense discussion in the github issue
- [ :bust_in_silhouette: rotanid] Blocker: mt7622: new installs have no wifi-config
    - https://github.com/freifunk-gluon/gluon/issues/3482
- [ :bust_in_silhouette: rotanid] Gluon 2025.1
    - https://github.com/freifunk-gluon/gluon/milestone/24
    - We would like to see a Release this year.
    - There are currently two hard blockers and a bunch of nice to haves.
    - A meetup in November is planned (probably 2025-11-18 20:00 CET) to take a look at the progress.