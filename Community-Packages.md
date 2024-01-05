There are various packages for Gluon that have been developed in the communities and never made it into the core of Gluon, because they were too special, lacked code quality requirements or didn't conform to the maintainers' understanding of what Gluon is and should be.

Here, we want to compile a list of some packages that may be of use to others but their developers. **Please note** that these packages may have security issues, missing internationalization and references to their community of origin.

* **[Channel survey](https://github.com/FreifunkBremen/ffhb-packages/tree/master/ffhb/gluon-channel-survey)**:
  Scan for neighbouring WiFi cells and report a histogram of channels via Alfred. ([Example data](https://gist.github.com/jplitza/f29d9151c94f520fc4bc#file-channelsurvey-json))
    * Tested on: 2015.1
    * Community: Bremen
* **[WiFi aliases](https://github.com/freifunk-fulda/fffd-packages/tree/testing/gluon-fffd-wifi-aliases)**:
  Define more than one ESSID for the client network.
    * Tested on: ????
    * Community: Fulda

Please expand this list with your own package developments if you think they might be useful to others! But please only include packages that can be built with "vanilla" Gluon, no patched Gluon trees and no dependencies on those.

## Main Community Packages Repository

To reduce the amount of different used package versions out in the wild, a centralized community-packages repository has been established [and is found here](https://github.com/freifunk-gluon/community-packages/).

This repository is generally better maintained and allows to work together on the same version, allowing for easier contributions.

## Community repositories
While not every community has its own package repository and not every package in it is useful for other communities, if you are looking for a functionality that is not provided by Gluon core or the packages above, maybe you will find something in those repositories:

* [Gluon Community Packages (GCP)](https://github.com/freifunk-gcp)
* [Aachen](https://github.com/ffac/gluon-ssid-changer)
* [Bremen](https://github.com/FreifunkBremen/ffhb-packages/)
* [Darmstadt](https://github.com/freifunk-darmstadt/ffda-packages)
* [Dresden](https://github.com/c3d2/gluon-packages/tree/patched/gluon)
* [Frankfurt am Main](https://github.com/freifunk-ffm/packages)
* [Fulda](https://github.com/freifunk-fulda/fffd-packages/)
* [Gütersloh](https://github.com/search?utf8=%E2%9C%93&q=ffgt_packages&type=Repositories&ref=searchresults)
* [Hamburg](https://github.com/freifunkhamburg/ffhh-packages)
* [Hannover](https://github.com/freifunkh/ffh-packages)
* [Hochstift](https://git.c3pb.de/freifunk-pb/ffho-packages/tree/master/ffho)
* [Kiel](https://github.com/freifunk-kiel/ffki-packages)
* [Mayen-Koblenz](https://github.com/FreifunkMYK/gluon-packages-extra)
* [Mainz, Wiesbaden & Umgebung](https://github.com/freifunk-mwu/packages-ffmwu/tree/master)
* [München](https://github.com/freifunkMUC/gluon-packages)
* VfN-NRW [Offline SSID](https://github.com/VfN-NRW/offline-ssid), [legacy-stats](https://github.com/VfN-NRW/legacy-stats)
* [Freifunk Rheinland e.V.](https://github.com/ffrl/ffrl-packages)
* [Troisdorf](https://github.com/Freifunk-Troisdorf/packages)

Again, please add your own community package repository, no matter if it currently contains packages that you consider useful for anybody else.