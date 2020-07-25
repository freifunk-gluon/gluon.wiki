# Release life cycle

The Gluon maintainers are releasing new versions on an irregular schedule, depending on the state of the master branch concerning the stability of new features and OpenWrt updates.

Minor releases appear in each of the supported branches on a regular basis, carrying backported fixes and updates to the OpenWrt base (kernel updates and bugfixes).

The support for a release usually ends some time after the next major release. Exceptions to the rule do exist.

| Gluon Branch  | OpenWrt Release | Release Date | End of Support              | Comment |
|---------------|-----------------|--------------|-----------------------------|---------|
| v2014.3.x     | 12.09           | 2014-08-02   | | VPN over IPv6 and other IPv6 improvements
| v2014.4.x     | 14.07           | 2014-12-30   | | added batman-adv compat15
| v2015.1.x     | 14.07           | 2015-05-16   | | added mesh-on-lan, other targets than ar71xx-generic
| v2016.1.x     | 15.05           | 2016-02-08   | | added status page, 802.11s
| v2016.2.x     | 15.05           | 2016-09-21   | |
| v2017.1.x     | lede-17.01      | 2017-06-10   | | 
| v2018.1.x     | lede-17.01      | 2018-07-08   | | added multidomain, vxlan, BATMAN_V
| v2018.2.x     | 18.06           | 2018-12-29   | 2019-09-13 (v2018.2.3)      |
| v2019.1.x     | 18.06           | 2019-09-14   | 2020-12 | Last release with IBSS & batman-adv compat14 support
| v2020.1.x     | 19.07           | 2020-02-10   | 2020-09 |
| v2020.2.x     | 19.07           | 2020-07-19   | 2020-12 | added device classes (tiny/standard), WPA3-features