# Overview

Multicast applications are often not that interesting with only a few listeners. The strength of multicast over unicast unfolds the more multicast listeners participate. On the other hand multicast applications are still niche, leading to a chicken and egg problem.

One way to address this issue could be to make sure multicast packets in one Freifunk Gluon domain can reach any other domain or even other Freifunk communities. A protocol which can achieve this is PIM, Protocol Independent Multicast. The following describes the setup of how this was achieved in a test between Freifunk Lübeck (currently uses a 200 nodes single domain setup) and a domain at Freifunk Vogtland via [pim6sd](https://github.com/troglobit/pim6sd/).

![pim-gluon-setup](https://github.com/freifunk-gluon/gluon/assets/350145/b4e93ed0-cd3a-42c1-b44a-2cbece649b01)
[pim-gluon-setup.svg](https://github.com/freifunk-gluon/gluon/assets/350145/6b263f6a-c4bf-4360-ac52-07ceeb9d4c7e)

In this test case "Server @FFHL" and "Server @FFV" are actually both on the same physical server at FFHL. And the link between the pim6sd containers is then a veth pair installed via Proxmox (interface "ff_hl_v_mc_link" below). But the link between these containers can be a VPN tunnel interface instead, too.

![pim-gluon-setup-interfaces](https://github.com/user-attachments/assets/86ecaf74-6cad-49b0-9595-a8a2e29f2fa6)
[pim-gluon-setup-interfaces.svg](https://github.com/user-attachments/assets/a634e7be-ce54-4072-8ab0-9a6baba2e3b4)

# Configuration

## Gluon

A standard Gluon. All nodes in the network need at least Gluon v2021.1, to have the batman-adv multicast optimizations enabled. Nodes with multicast listeners wanting to receive routed multicast packets need at least Gluon v2021.1(check). Nodes with a multicast sender wanting to have their packets routed need at least Gluon v2022.1 (for batman-adv v2019.3). Nodes with a multicast router (like what this page focuses on) need at least Gluon v2023.2.

It is also recommended to have all nodes at least on batman-adv v2024.0, to be able to make use of the new batman-adv multicast packet type (either through the upcoming Gluon / OpenWrt 24.10 release, or through the [gluon-batman-adv-next](https://github.com/T-X/gluon-batman-adv-next/) package feed, which also works for the deprecated 4/32MB devices.

It is also highly recommended to have [gluon-mesh-batman-adv-brmldproxy](https://github.com/freifunk-gluon/gluon/pull/2995) installed on all nodes that have multicast listeners wanting to receive routed multicast packets and nodes that have a multicast router. Alternatively, but not very recommended, especially with larger broadcast domains, nodes with such multicast listeners and multicast routers would need to have [filter_membership_reports=true in their site.conf](https://gluon.readthedocs.io/en/latest/user/site.html#configuration).

**Check the output of `batctl mcast_flags`**. It should basically just show `[U... . .]` for/on all nodes. Except for the pim6sd, multicast router Gluon node the flags should show `[U... R6.]`. Any extra flag in there will likely mean that this or some other node will receive many more packets than necessary. See the [batctl README](https://git.open-mesh.org/batctl.git/blob/refs/heads/main:/README.rst) for details.

### Gluon Multicast Version History

_Mainly for my own reference, to justify the version requirements outlined in the previous paragraph._

Milestones:

* [0]: Gluon v2021.1: batman-adv multicast snooping reenabled
  * https://gluon.readthedocs.io/en/latest/releases/v2021.1.html#multicast-optimizations-batman-adv
* [1]: batman-adv v2019.2: Multicast-to-multi-unicast
* [2]: batman-adv v2019.3: Preliminary routable IPv6 multicast address support
* [3]: batman-adv v2021.2: Full MRD (Multicast Router Discovery, RFC4286) support
* [4]: Linux (bridge) 5.14: Full MRD support
* [5]: batman-adv v2024.0: batman-adv multicast packet type

| Gluon         | OpenWrt       | Linux   | batman-adv  |
| ------------- | ------------- | ------- | ----------- |
| 2021.1[0]     | 19.07         | 4.14    | v2019.2[1]  |
|               |               |         | v2019.3[2]  |
| -             | 21.02         | 5.4     | v2021.1     |
|               |               |         | v2021.2[3]  |
| 2022.1        | 22.03         | 5.10    | v2022.0     |
|               |               | 5.14[4] |             |
| 2023.2        | 23.05         | 5.15    | v2023.1     |
|               |               |         | v2024.0[5]  |
| main          | 24.10         | 6.6     | v2024.3     |

## pim6sd container

The following examples are for a pim6sd container at FFHL. Addresses and prefixes need to be changed appropriately for another community/domain.

### systemd-networkd

/etc/systemd/network/20-eth0-pim-router-id.network:

```
# /etc/systemd/network/20-eth0-pim-router-id.network
[Match]
Name=eth0

[Network]
Address=2001:67c:2d50::2/128
```

/etc/systemd/network/25-pim-router-id.netdev:

```
# /etc/systemd/network/25-pim-router-id.netdev
[NetDev]
Name=pim-router-id
Kind=dummy
```

25-pim-router-id.network:

```
# /etc/systemd/network/25-pim-router-id.network
[Match]
Name=pim-router-id

[Network]
Address=2001:67c:2d50::2/128

[Link]
Multicast=true
```

25-ff_hl_v_mc_link.network:

```
# /etc/systemd/network/25-ff_hl_v_mc_link.network
[Match]
Name=ff_hl_v_mc_link
```

### Babel

Babel will take care of learning unicast addresses from neighbors and neighbors' neighbors on ff_hl_v_mc_link. PIM relies on previously established unicast routing table. Without Babel in this case PIM would (try to) route multicast packets via its IPv6 default route over eth0 and the Gluon mesh node. Instead of using the direct link through the ff_hl_v_mc_link interface.

/etc/default/babeld:

```
# Defaults for babeld initscript
# sourced by /etc/init.d/babeld

# List of interfaces on which the protocol should operate
INTERFACES="ff_hl_v_mc_link"

# Additional arguments
DAEMON_ARGS="-S /var/lib/babeld/state"
```

ToDo:
* check if maybe only redistributing the PIM router ID IP addresses would be enough? E.g. by adding something like: `redistribute local deny; redistribute local if pim-router-id allow`
* for [Source-Specific-Multicast](https://en.wikipedia.org/wiki/Source-specific_multicast) we would probably not only need to advertise /128 host routes from multicast routers, but also the full unicast subnet?
* a better way and to integrate with [ICVPN](https://github.com/freifunk/icvpn/) later would probably be to use [Multiprotocol BGP](https://en.wikipedia.org/wiki/Multiprotocol_BGP):
** BGP routers which support PIM / multicast routing should announce their unicast routes (for the multicast use-case) in the MP-BGP channel "ipv4 multicast" / "ipv6 multicast"?


### pim6sd

_Source:_ https://github.com/troglobit/pim6sd

* learn PIM router ID from pim-router-id interface
* MLD: learn local multicast listeners on eth0
* PIM: learn remote/routed multicast listeners + multicast senders on ff_hl_v_mc_link

/etc/pim6sd.conf:

```
# /etc/pim6sd.conf
# disable all interfaces by default
default_phyint_status disable;

# enable the pim-router-id interface first to acquire the correct primary address
phyint pim-router-id enable;

# Even with "nolistener", MLD reports will be parsed.
# However this allows disabling the MLD querier.
# Gluon provides the querier and we use mrdisc to
# announce ourself via MRD.
phyint eth0 nolistener mld_version any enable;

# This one is for PIM / routing, not listeners / MLD.
# Add more interfaces as required below
phyint ff_hl_v_mc_link nolistener enable;

# configure rendezvous point for the personal multicast prefix
cand_rp pim-router-id;
group_prefix ff7e:240:2001:67c:2d50::/96;
```

#### Embedded Rendezvous Point (RP) Calculation

Embedded RP, [RFC3956](https://www.rfc-editor.org/rfc/rfc3956#section-4), allows you to derive your own multicast subnet from your unicast prefix. `group_prefix ff7e:240:2001:67c:2d50::/96` above was calculated as follows:
* Pattern: `ff7e:<RIID><plen>:<prefix>::/96`
  * Prefix at FFHL: `2001:67c:2d50::/64`
  * Prefix length: `64 == 0x40`
  * RIID: An arbitrary number between `0x1` and `0xf`, for instance `0x2`
* Result:
  * Multicast prefix: `ff7e:240:2001:67c:2d50::/96`
  * RP address: `2001:67c:2d50::<RIID>` -> `2001:67c:2d50::2`

### mrdisc

_Source:_ https://github.com/troglobit/mrdisc

Announce our own multicast router to upstream / our Gluon node via MRD (Multicast Router Discovery, [RFC4286](https://datatracker.ietf.org/doc/html/rfc4286)). batman-adv will detect this and will then route all routeable IPv6 multicast packets to this node. With the [gluon-mesh-batman-adv-brmldproxy](https://github.com/freifunk-gluon/gluon/pull/2995) package a Gluon node will also enable its MLD querier (candidate), so that this host and its pim6sd daemon will be able to learn about multicast listeners/receivers from their (proxied) MLD reports in response to an MLD query.

/etc/systemd/system/mrdisc@.service:

```
# /etc/systemd/system/mrdisc@.service
# https://github.com/troglobit/mrdisc
# enable like this for instance: $ systemctl enable mrdisc@eth0.service
[Unit]
Description=Multicast Router Discovery daemon (RFC4286)
BindsTo=pim6sd.service

[Service]
Type=exec
RestartSteps=10
RestartMaxDelaySec=30
Restart=always
ExecStart=mrdisc -6 %i

[Install]
WantedBy=multi-user.target
```

Then run:
* `systemctl enable mrdisc@eth0.service`