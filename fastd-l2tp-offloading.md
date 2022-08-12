# fastd l2tp offloading config for Supernodes

In addition to the [General Steps outlined in the docs](https://gluon.readthedocs.io/en/latest/features/vpn.html#fastd) here are some concrete examples how the Network config could be done.

## Hooks and Scripts

* https://git.darmstadt.ccc.de/ffda/infra/salt/-/tree/master/fastd/files/hooks
  * Peer interfaces are configured as isolated bridge ports in a bridge that is connected to a batman-adv switch
    * This allows letting daemons like [mesh-announce](https://github.com/ffnord/mesh-announce) listen on the bridge instead of needing to do that on all interfaces.
  * Expects the bridge to be preconfigured outside of fastd
  * Establish hook (`up`) expects bridge name as first argument

## systemd-networkd


### FFRN Config

Within the fastd config on our Gateways the `interface` config option is set to `dom0p-%k`.

```
# grep %k /etc/fastd/dom0_1312/fastd.conf
interface "dom0p-%k";
```

#### dom{{ domain_id }}-bat

```ini
# cat /etc/systemd/network/45-bat-dom{{ domain_id }}.netdev

[NetDev]
Description=Netdev Config for Domain {{ domain_id }} B.A.T.M.A.N. Advanced interface 
Name=dom{{ domain_id }}-bat
Kind=batadv
MACAddress={{ mac_address }}}

[BatmanAdvanced]
OriginatorIntervalSec=5
RoutingAlgorithm=batman-iv
GatewayMode=server
GatewayBandwidthDown=900M
GatewayBandwidthUp=900M
DistributedArpTable=True
HopPenalty=60
```

```ini
# cat /etc/systemd/network/45-bat-dom{{ domain_id }}.network 

[Match]
Name=dom{{ domain_id }}-bat

[Network]
Description=Network Config for Domain {{ domain_id }} B.A.T.M.A.N. Advanced interface
IPv6AcceptRA=False
```

#### dom{{ domain_id }}p-peers

```ini
# cat /etc/systemd/network/75-dom{{ domain_id }}p-peers.netdev 

[NetDev]
Description=Bridge for all fastd Domain {{ domain_id }} tap interfaces
Name=dom{{ domain_id }}p-peers
Kind=bridge

[Bridge]
STP=off
```

```ini
# cat /etc/systemd/network/75-dom{{ domain_id }}p-peers.network 

[Match]
Name=dom{{ domain_id }}p-peers
Kind=bridge

[Network]
Description=Bridge for all fastd Domain {{ domain_id }} tap interfaces
IPv6AcceptRA=False
BatmanAdvanced=dom{{ domain_id }}-bat
```

#### dom{{ domain_id }}p-*

Match all Domain {{ domain_id }} tap interfaces and add them as isolated Interfaces to the `dom{{ domain_id }}p-peers` bridge.

```ini
# cat /etc/systemd/network/77-vpn-dom{{ domain_id }}-peer.network 

[Match]
Name=dom{{ domain_id }}p-*

[Network]
Description=Network Config for all Domain {{ domain_id }} fastd tap interfaces
IPv6AcceptRA=False
Bridge=dom{{ domain_id }}p-peers

[Bridge]
Isolated=True
```