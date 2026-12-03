On this page you can find various commands to manage your Gluon based node using the command line. You can access the command line remotely using SSH if you've added your public key or defined a password in the configuration wizard. All nodes should be accessible using their IPv6 addresses. If in doubt ask your local community on how to find your devices IPv6 address.

# Basics
Most settings can be changed using the UCI configuration tool.

## shell
On the console you have a Linux `busybox` shell with a limited command set.

## UCI
You read the current value with

````shell
uci get <config>.<section>.<option>
````

If you don't know where to find a certain value search for it with

````shell
uci show | grep searchpattern
````

for setting a value you use

````shell
uci set <config>.<section>.<option>="new value"
````

If the variable is a list, for example `fastd.mesh_vpn.method`, use `uci set` to set the first list array element and every further element add with

````shell
uci add_list <config>.<section>.<option>="new list element"
````

or `del_list` to Remove the given string from an existing list option:

````shell
del_list <config>.<section>.<option>="list element"
````

See also the [UCI Documentation](https://wiki.openwrt.org/doc/uci)

Your Gluon Release may have some custom scripts, which use temporary UCI state to do some of its magic. So it may be a good idea to check changes before commit:

````shell
uci changes
````

If you are fine with the changes, you can commit them all at once with `uci commit` or just individual sections (e.g. gluon section) using:

````shell
uci commit gluon
````

# Common Tasks

## Show Information about Node

```shell
gluon-info
```
This will show some Human Readable stats about a Node. Otherwise, the following commands will return specifics:

## Reboot
````shell
reboot
````

## (Re-)entering config mode

```shell
gluon-enter-setup-mode
```

<details>
  <summary>Manual Steps for Versions from before v2022.1 (click to show)</summary>

````shell
uci set gluon-setup-mode.@setup_mode[0].enabled='1'
uci commit gluon-setup-mode
reboot
````

</details>

## Leaving config mode from CLI

Similar to entering the config mode, one can leave the setup mode.
This is useful after setting some settings on the CLI or by just using the default configuration.
The required commands for this are:

```shell
uci set gluon-setup-mode.@setup_mode[0].enabled='0'
uci set gluon-setup-mode.@setup_mode[0].configured='1'
uci commit gluon-setup-mode
gluon-reconfigure
reboot
```

## Install new firmware via commandline

Nowadays, sysupgrade supports upgrading from a given URL and takes care of everything else

````shell
sysupgrade [FIRMWAREURL]
````

<details>
  <summary>Manual Steps for Versions from before v2020.1 (click to show)</summary>

````shell
cd /tmp/
echo 3 > /proc/sys/vm/drop_caches
wget [FIRMWAREURL]
echo 3 > /proc/sys/vm/drop_caches
sysupgrade [NAMEOFFIRMWAREFILE]
````
</details>

As an alternative to wget you can push the firmware file from your client using `scp -O` into `/tmp`

## Add SSH public key

````shell
cat ~/.ssh/your_public_rsa_key.pub | ssh root@$ROUTER_IP 'cat >> /etc/dropbear/authorized_keys'
````

ed25519 keys are supported since v2022.1

## Enable login via SSH password

````shell
passwd
````
Then enter your chosen password twice.

## Disable login via SSH password

````shell
passwd -l root
````

## Show number of connected clients

````shell
batctl tl | grep -cEo "\[.*W.*\]+"
````

### Show router model
````shell
# With vendor and hardware version (example: "tp-link-tl-wdr4300-v1")
lua -e 'print(require("platform_info").get_image_name())'
# With vendor and hardware version (human readable, example: "TP-Link TL-WDR4300 v1")
lua -e 'print(require("platform_info").get_model())'
# Only type of router (example: "tl-wdr4300")
lua -e 'print(require("platform_info").get_board_name())'
````

### Show installed gluon version
````shell
# Gluon version (example: "v2023.1")
cat /lib/gluon/gluon-version
# Build version (example: "2023.1.0-stable-2016-06.05")
cat /lib/gluon/release
````

## Show Current Site

````shell
gluon-show-site
````

## Switching the domain

Select a domain from `ls /lib/gluon/domains/` to switch to and then:

```shell
gluon-switch-domain newdomaincode
```
<details>
  <summary>show steps prior to v2021.1 (click to show)</summary>

```shell
uci set gluon.core.domain="newdomaincode"
gluon-reconfigure
reboot
```

</details>

## Change autoupdater branch

````shell
uci set autoupdater.settings.enabled=1
uci set autoupdater.settings.branch=stable
uci commit autoupdater
autoupdater -f
````

To overrule the current branch setting for a single time, use:

````shell
autoupdater -b [NAMEOFBRANCH] -f
````

To do an update to a firmware lacking enough signatures

````shell
uci set autoupdater.stable.good_signatures='1'
autoupdater -f
````

## Running command on WAN interface

By default, commands you run on gluon use routing and DNS of the Freifunk mesh.
You can run a command "on the WAN interface", using the WAN DNS, by wrapping it in `gluon-wan-dns`:

```shell
gluon-wan-dns nslookup heise.de
gluon-wan-dns ping 1.1.1.1
```

`gluon-wan-dns` only affects DNS. For regular traffic, IPv4 is always sent over the Uplink/WAN port, IPv6 always over mesh (except for destination addresses that are directly reachable via Uplink/WAN.

> [!NOTE]
> gluon-wan-dns was named gluon-wan before v2025.1.x

# Node Information

## Setting location

### Check Location settings

````shell
uci show gluon-node-info
````
````text
gluon-node-info.@location[0]=location
gluon-node-info.@location[0].share_location=1
gluon-node-info.@location[0].latitude=53.834470
gluon-node-info.@location[0].longitude=10.702518
gluon-node-info.@location[0].altitude=11.51
````

### Set and Share Location

````shell
uci set gluon-node-info.@location[0].latitude=53.834470
uci set gluon-node-info.@location[0].longitude=10.702518
uci set gluon-node-info.@location[0].altitude=11.51
uci set gluon-node-info.@location[0].share_location=1
uci commit gluon-node-info
````

### Don't Share Location

````shell
uci set gluon-node-info.@location[0].share_location=0
uci commit gluon-node-info
````

## Setting contact

````shell
uci get gluon-node-info.@owner[0] || uci add gluon-node-info owner
uci set gluon-node-info.@owner[0].contact=example@example.com
uci commit gluon-node-info
````

### Check settings

````shell
$ uci show gluon-node-info
....
gluon-node-info.@owner[0]=owner
gluon-node-info.@owner[0].contact=example@example.com
````

## Changing hostname
````shell
$ pretty-hostname newhostname-with-utf8-support
...
root@newhostname-with-utf8-support:~#
````

### Check settings
````shell
$ pretty-hostname
....
hostname-with-utf8-support
````

<details>
  <summary>Showing / Setting Hostname without pretty-hostname (click to show)</summary>

*Note*: this paragraph is meant for routers with old firmware, that may not have 'pretty-hostname', yet.
This way utf8-support is not given.

#### Setting Hostname without pretty-hostname

````shell
uci set system.@system[0].hostname='newname'
uci commit system
/etc/init.d/system reload
````

#### Showing Hostname without pretty-hostname
````shell
$ uci show system
....
system.@system[0].hostname='newname'
````

</details>


# Connectivity

## Network Reconfiguration

Starting with release 2022.1, the wired network configuration is rebuilt from `/etc/config/gluon` upon each `gluon-reconfigure`. Therefore the network configuration is overwritten at least with every firmware upgrade.

Update-Safe configuration can be achieved using the roles API to attach `uplink`, `mesh` or `client` to ports - or add VLAN configurations.

Note, that the role `uplink` enables access to the private WAN network on ports, but does not require to actually have `mesh_vpn` enabled (and does not interfer with such settings.

## Show switch infos like link status and negotiated speeds (swconfig)

````shell
swconfig dev switch0 show
````

or use `gluon-info`.

## Uplink-Related

The VPN-Uplink (Mesh-VPN) can be enabled and disabled via console.

### fastd

#### Enable fastd (gluon >=v2019.1)
Since Gluon v2019.1, mesh-vpn is configured independently of the used VPN software.
```shell
uci set gluon.mesh_vpn.enabled=1
/lib/gluon/mesh-vpn/update-config
uci commit gluon.mesh_vpn.enabled
/etc/init.d/fastd generate_key mesh_vpn
18fa75d1808692f04770bedf30c42dac24585d331560c545d70dd27f22a05648
```

#### Disable fastd (gluon >=v2019.1)
Since Gluon v2019.1, mesh-vpn is configured independently of the used VPN software.
```shell
/etc/init.d/fastd stop
uci set gluon.mesh_vpn.enabled=0
/lib/gluon/mesh-vpn/update-config
uci commit gluon
```

<details>
<summary>Instructions for Gluon < v2019.1 (click to show)</summary>
<br>

#### Enable fastd (gluon <v2019.1)

````shell
$ uci set fastd.mesh_vpn.enabled=1
$ uci commit fastd
$ /etc/init.d/fastd generate_key mesh_vpn
18fa75d1808692f04770bedf30c42dac24585d331560c545d70dd27f22a05648
````

#### Disable fastd (gluon <v2019.1)

````shell
/etc/init.d/fastd stop
uci set fastd.mesh_vpn.enabled=0
uci commit fastd
````

*Note*: "/etc/init.d/fastd stop" won't stop fastd process if enabled=0.

</details>

This will disable Mesh-VPN permanently. If you just want to disable it for example for one hour or until reboot, the preferred method is the following:

#### Disable fastd for a limited time

You can remotely stop fastd for a while with this script from your console

````shell
SECONDS=3600 # one hour
ssh root@your:ipv6::addr:ess '(/etc/init.d/fastd stop && sleep '$SECONDS' && /etc/init.d/fastd start)&'
````

#### Enable null@l2tp fastd connections

This requires at least v2022.1 and that the `gluon-mesh-vpn-fastd-l2tp` package was included during the build process.
Later can be checked via `opkg status gluon-mesh-vpn-fastd-l2tp` (no output means it's missing).

You should check your currently fastd connection methods:

````shell
uci show fastd.mesh_vpn.method
````

Then delete all:

````shell
uci del fastd.mesh_vpn.method
````

and add null@l2tp at first and then the others:

````shell
uci add_list fastd.mesh_vpn.method=null@l2tp
uci add_list fastd.mesh_vpn.method=null
# ...
````
Finally commit the changes and restart fastd:

````shell
uci commit fastd.mesh_vpn.method
/etc/init.d/fastd restart
````

*Note*: Your community's servers need to support null@l2tp connections.

#### Show fastd public key

````shell
/etc/init.d/fastd show_key mesh_vpn
~>18fa75d1808692f04770bedf30c42dac24585d331560c545d70dd27f22a05648
````

#### Show fastd private key

````shell
uci get fastd.mesh_vpn.secret
1234567890123456789012345678901234567890123456789012345678901234
````

#### Set existing fastd private key

````shell
uci set fastd.mesh_vpn.enabled=1
uci set fastd.mesh_vpn.secret=1234567890123456789012345678901234567890123456789012345678901234
uci commit fastd
/etc/init.d/fastd stop; /etc/init.d/fastd start
````

Depending on the setup your community uses this can be helpful to avoid reregistration of your node due to new fastd keys

### Tunneldigger
#### Enable Tunneldigger

````shell
$ uci set tunneldigger.mesh_vpn.enabled=1
$ uci commit tunneldigger
$ /etc/init.d/tunneldigger restart
````

#### Disable Tunneldigger

````shell
/etc/init.d/tunneldigger stop
uci set tunneldigger.mesh_vpn.enabled=0
uci commit tunneldigger
````
This will disable Mesh-VPN permanently. If you just want to disable it for example for one hour or until reboot, the preferred method is the following:

#### Disable Tunneldigger for a limited time

You can remotely stop Tunneldigger for a while with this script from your console

````shell
SECONDS=3600 # one hour
ssh root@your:ipv6::addr:ess '(/etc/init.d/tunneldigger stop && sleep '$SECONDS' && /etc/init.d/tunneldigger start)&'
````

### VPN bandwidth limitation

#### Limit Bandwidth (Gluon >=v2019.1)
Since Gluon v2019.1, bandwidth limitations are configured independently of the used VPN software.
```shell
uci set gluon.mesh_vpn.limit_egress=800    # upload 0.8 Mbit/s
uci set gluon.mesh_vpn.limit_ingress=5000  # download 5.0 Mbit/s
uci set gluon.mesh_vpn.limit_enabled=1
uci commit gluon
gluon-reconfigure && service network restart  
```

<details>
  <summary>Steps for Versions before v2019.1 (click to show)</summary>

#### Limit Bandwidth with fastd (Gluon <2019.1)

````shell
uci set simple-tc.mesh_vpn.limit_egress=800    # upload 0.8 Mbit/s
uci set simple-tc.mesh_vpn.limit_ingress=5000  # download 5.0 Mbit/s
uci set simple-tc.mesh_vpn.enabled=1
uci commit simple-tc
/etc/init.d/fastd restart
````
*Note*: Ingress (download) bandwidth limiting with simple-tc is probably not going to work effectively, because the node has no influence on how much data is directed towards it and can only queue or drop overflowing packets, thus degrading the connection rather than limiting it's speed. Use with caution.

*Also Note*: It is not a good idea to set the upload Bandwidth below 200 (or below 500 in large meshes)

#### Limit Bandwidth with Tunneldigger (Gluon 2018.2.x)
```shell
uci set tunneldigger.mesh_vpn.limit_bw_down=5000  # download 5.0 Mbit/s
uci set simple-tc.mesh_vpn.limit_egress=800       # upload 0.8 Mbit/s
uci set simple-tc.mesh_vpn.enabled=1
uci commit tunneldigger
uci commit simple-tc
```
*Note*: Tunneldigger sets the download bandwidth limit on the gateway server, therefor the note about simple-tc above does not apply and download traffic limiting is probably going to work fine.

*Also Note*: It is not a good idea to set the upload Bandwidth below 200 (or below 500 in large meshes)

</details>

### Set a static IPv4 for the WAN-Port
````shell
uci set network.wan.proto=static
uci set network.wan.ipaddr=XXX.XXX.XXX.XXX
uci set network.wan.netmask=XXX.XXX.XXX.XXX
uci set network.wan.gateway=XXX.XXX.XXX.XXX
uci commit network
/etc/init.d/network restart
````

#### DNS server

````shell
uci add_list gluon-wan-dnsmasq.@static[0].server=XXX.XXX.XXX.XXX
uci commit gluon-wan-dnsmasq
/etc/init.d/gluon-wan-dnsmasq restart
````

### Enable DHCP for the WAN-Port
````shell
uci set network.wan.proto=dhcp
uci commit network
/etc/init.d/network restart
````

### Disable DHCP+DHCPv6 on WAN port
````shell
uci set network.wan.proto=none
uci set network.wan6.proto=none
uci commit network
/etc/init.d/network restart
````

### Mesh VXLAN ID (>=2018.1)
The VXLAN ID can be discovered from the `domain_seed`.

````shell
lua -e 'print(tonumber(require("gluon.util").domain_seed_bytes("gluon-mesh-vxlan", 3), 16))'
````

### Mesh on LAN

> [!NOTE]
> The following commands use the roles API and require Gluon >= v2022.1. On older versions use the instructions in the collapsible section below.

#### activate

````shell
uci add_list gluon.iface_lan.role='mesh'
uci commit gluon
gluon-reconfigure
/etc/init.d/network restart
````

#### disable

````shell
uci del_list gluon.iface_lan.role='mesh'
uci commit gluon
gluon-reconfigure
/etc/init.d/network restart
````

<details>
<summary>Instructions for Gluon < v2022.1 (click to show)</summary>

#### activate (Gluon >=2018.1)
````shell
uci set network.mesh_lan.disabled=0
for ifname in $(cat /lib/gluon/core/sysconfig/lan_ifname); do
  uci del_list network.client.ifname=$ifname
done
uci commit network
/etc/init.d/network restart
````

#### deactivate (Gluon >=2018.1)
````shell
uci set network.mesh_lan.disabled=1
for ifname in $(cat /lib/gluon/core/sysconfig/lan_ifname); do
  uci add_list network.client.ifname=$ifname
done
uci commit network
/etc/init.d/network restart
````

#### activate (Gluon >=2016.1.x)
````shell
uci set network.mesh_lan.auto=1
for ifname in $(cat /lib/gluon/core/sysconfig/lan_ifname); do
  uci del_list network.client.ifname=$ifname
done
uci commit network
/etc/init.d/network restart
````

#### deactivate (Gluon >=2016.1.x)
````shell
uci set network.mesh_lan.auto=0
for ifname in $(cat /lib/gluon/core/sysconfig/lan_ifname); do
  uci add_list network.client.ifname=$ifname
done
uci commit network
/etc/init.d/network restart
````

</details>


### Mesh on WAN
This will change the behaviour of the WAN port (on most devices the blue port) so you can directly connect other nodes on the WAN port that also have enabled any of Mesh-on-WAN or Mesh-on-LAN.

> [!NOTE]
> The following commands use the roles API and require Gluon >= v2022.1. On older versions use the instructions in the collapsible section below.

#### activate

````shell
uci add_list gluon.iface_wan.role='mesh'
uci commit gluon
gluon-reconfigure
/etc/init.d/network restart
````

#### disable

````shell
uci del_list gluon.iface_wan.role='mesh'
uci commit gluon
gluon-reconfigure
/etc/init.d/network restart
````

<details>
<summary>Instructions for Gluon < v2022.1 (click to show)</summary>

#### activate (Gluon >=2018.1.x)
````shell
uci set network.mesh_wan.disabled=0
uci commit network
/etc/init.d/network restart
````

*Note:*

1. If you now connect your WAN port to your Home Router too and don't configure some additional VLAN, the whole mesh traffic will also be pushed into your local network, which might cause problems.
2. Be sure to have [VPN disabled](#disable-fastd-gluon-v20191), otherwise this connection would build up another fastd tunnel inside the Freifunk net.

#### deactivate (Gluon >= 2018.1.x)
````shell
uci set network.mesh_wan.disabled=1
uci commit network
/etc/init.d/network restart
````

#### activate (Gluon <=2017.1.x)
````shell
uci set network.mesh_wan.auto=1
uci commit network
/etc/init.d/network restart
````

#### deactivate (Gluon <= 2017.1.x)
````shell
uci set network.mesh_wan.auto=0
uci commit network
/etc/init.d/network restart
````
</details>

#### create a Mesh VLAN on one port

You can add mesh-on-lan in a given VLAN on one port (for example while the `lan` ports have the client role).
Here, we are creating a new interface with tagged VLAN 8

> [!NOTE]
> This requires Gluon >= v2022.1 (roles API).

````shell
uci set gluon.iface_lan_vlan8=interface
uci set gluon.iface_lan_vlan8.name='eth0.8'
uci add_list gluon.iface_lan_vlan8.role='mesh'
uci commit gluon
gluon-reconfigure
reboot
````

#### switch to legacy mode (without VXLAN, Gluon >=2018.1)
````shell
uci set network.mesh_wan.legacy='1'
uci commit network
/etc/init.d/network restart
````
use "legacy='0'" to enable VXLAN based meshing

### configure private WiFi from CLI

Configuring a private wifi is best possible using `web-private-wifi`.
Still doing this through CLI is sometimes needed.

> [!NOTE]
> The following commands use the roles API and require Gluon >= v2025.1. On older versions use the instructions in the collapsible section below.

```shell
SSID="privateWLANname"
KEY="yoursecret1337password"

uci add_list gluon.band_2g.role=private
uci add_list gluon.band_5g.role=private
uci set gluon.wireless.private_encryption=psk2
uci set gluon.wireless.private_ssid="$SSID"
uci set gluon.wireless.private_key="$KEY"
uci commit gluon
gluon-reconfigure
wifi
```

Please replace $SSID by the name of the WLAN and $KEY by your passphrase (8-63 characters). If you have two radios (e.g. 2.4 and 5 GHz) you need to add the role to both bands.

It may also be disabled by running:

```shell
uci del_list set gluon.band_2g.role=private
uci commit gluon
gluon-reconfigure
wifi
```

<details>
  <summary>Steps for Versions before v2025.1.x (click to show)</summary>

Given a radio name `radio0`, this is given as:

```shell
RID=0
SSID="privateWLANname"
KEY="yoursecret1337password"
uci set wireless.wan_radio$RID=wifi-iface
uci set wireless.wan_radio$RID.device=radio$RID
uci set wireless.wan_radio$RID.network=wan
uci set wireless.wan_radio$RID.ifname=wan_radio$RID
uci set wireless.wan_radio$RID.mode=ap
uci set wireless.wan_radio$RID.encryption=psk2
uci set wireless.wan_radio$RID.ssid="$SSID"
uci set wireless.wan_radio$RID.key="$KEY"
uci set wireless.wan_radio$RID.disabled=0
uci set wireless.wan_radio$RID.macaddr="$($(echo "lua -e print(require('gluon.util').generate_mac(3+4*$RID))"))"
uci commit wireless
```

now you can add the next wifi `RID=1` for 5GHz and run the above commands again.
Finally restart the wifi network:

```
wifi
```

</details>

### Switching WAN network to LAN ports
#### WAN at all LAN ports (switch mode)

If you don't need Freifunk on LAN but do need more network ports of your local private network, you can use your router as switch.

> [!NOTE]
> The following commands use the roles API and require Gluon >= v2022.1. On older versions use the instructions in the collapsible section below.

Using the roles API this can be achieved with:
````shell
uci del_list gluon.iface_lan.role='client'
uci add_list gluon.iface_lan.role='uplink'
uci commit gluon
gluon-reconfigure
/etc/init.d/network restart
````

<details>
<summary>Instructions for Gluon < v2022.1 (click to show)</summary>

````shell
uci set network.client.ifname=local-port
uci add_list network.client.ifname=bat0
uci set network.wan.ifname=eth0
uci add_list network.wan.ifname=eth1
uci commit network
/etc/init.d/network restart
````

> [!NOTE]
> For the TP-LINK TL-WDR3600 / TL-WDR4300 / Archer C7 use `eth0.1` and `eth0.2` instead of `eth0` and `eth1`.
</details>

#### Client network on WAN ports (reverse switch mode)

````shell
uci del_list gluon.iface_wan.role='uplink'
uci add_list gluon.iface_wan.role='client'
uci del_list gluon.iface_lan.role='client'
uci add_list gluon.iface_lan.role='uplink'
uci commit gluon
gluon-reconfigure
/etc/init.d/network restart
````

<details>
<summary>Instructions for Gluon < v2022.1 (click to show)</summary>

```shell
uci set network.client.ifname=eth0
uci add_list network.client.ifname=local-port
uci add_list network.client.ifname=bat0
uci set network.wan.ifname=eth1
uci commit network
/etc/init.d/network restart
```
</details>

## Mesh topology

To fine-tune the mesh topology it can be helpful to set a batctl hop penalty.
This can be used for example to reduce the priority of the mesh-vpn in favor of a faster mesh-on-lan.

```shell
uci set gluon.mesh_vpn.batadv_hop_penalty='60'
uci commig gluon
gluon-reconfigure
service network restart
```

One can also investigate the default `batctl hop_penalty` and device specific hop penalty:

`batctl mesh-vpn hop_penalty`

This has impact on the routing decision of the B.A.T.M.A.N. layer.

# Wireless configuration

All tasks are per radio. If you've got only a single radio (2.4GHz only or 5GHz only) it is usually named radio0. On dualband devices you have to apply the setting to each radio. On dual-band devices the radios are usually named radio0 for 2.4GHz and radio1 for 5GHz. If in doubt check using uci show wireless - each radio should display a value "hwmode" - 11g or 11ng are 2.4GHz, 11a or 11na are 5GHz. The following examples are radio0 only.

## Helpful tools
`iw`, `iwinfo` e.g.
```
# list devices by phy and current radio properties (freq,channel,width,tx-power by phy# etc.)
iw dev
# show info for all devices
iwinfo
# list all connected clients to dev client0
iwinfo client0 assoclist
# both tools can do much more, ask them about it
iw --help
iwinfo --help
```

## Disable Client Network
This will disable the client network while the mesh network stays active.
The commands below persist this change in the gluon config. For temporary changes, use the previous instructions for the wireless section.

> [!NOTE]
> The following commands use the roles API and require Gluon >= v2025.1. On older versions use the instructions in the collapsible section below.

### deactivate
```shell
uci del_list gluon.band_2g.role=client
uci commit gluon
gluon-reconfigure
wifi
```

### activate
```shell
uci add_list gluon.band_2g.role=client
uci commit gluon
gluon-reconfigure
wifi
```

<details>
  <summary>Steps for Versions before v2025.1 or temporary changes (click to show)</summary>

### deactivate
````shell
uci set wireless.client_radio0.disabled=1
uci commit wireless
wifi
````

### activate
````shell
uci set wireless.client_radio0.disabled=0
uci commit wireless
wifi
````

</details>

## Disable IBSS/Ad-Hoc Mesh Network
<details>
  <summary>Steps for Versions from before v2021.1 (click to show)</summary>

### deactivate (Gluon >=2016.1.x)
````shell
uci set wireless.ibss_radio0.disabled=1
uci commit wireless
wifi
````
### activate (Gluon >=2016.1.x)
````shell
uci set wireless.ibss_radio0.disabled=0
uci commit wireless
wifi
````
If you have 2.4GHz and 5GHz, enable/disable both (or according to your needs):
````shell
uci set wireless.ibss_radio0.disabled=1
uci set wireless.ibss_radio1.disabled=1
uci commit wireless
wifi
````

</details>

## (de)activate 802.11s Mesh Network

> [!NOTE]
> The following commands use the roles API and require Gluon >= v2025.1. On older versions use the instructions in the collapsible section below.

### deactivate
```shell
uci del_list gluon.band_2g.role=mesh
uci commit gluon
gluon-reconfigure
wifi
```

### activate
```shell
uci add_list gluon.band_2g.role=mesh
uci commit gluon
gluon-reconfigure
wifi
```

<details>
  <summary>Steps for Versions before v2025.1.x (click to show)</summary>

### deactivate
````shell
uci set wireless.mesh_radio0.disabled=1
uci commit wireless
wifi
````

### activate
````shell
uci set wireless.mesh_radio0.disabled=0
uci commit wireless
wifi
````

</details>

## Change wireless channel
````shell
uci set wireless.radio0.channel=X
uci commit wireless
wifi
````

> [!NOTE]
> Please keep in mind changing the channel can prevent nearby devices from meshing with your router.

### Preserve changed channels during update

This ensures that the configured channel, htmode and band in `/etc/config/wireless` is not overwritten.

````shell
uci set gluon.wireless.preserve_channels='1'
uci commit gluon
````

<details>
<summary>Instructions for Gluon < v2022.1 (click to show)</summary>

````shell
uci set gluon-core.@wireless[0].preserve_channels='1'
uci commit gluon-core
````

</details>

## activate Outdoor Mode

Ensures that 5GHz channels >100 are used and disables wireless mesh on 5GHz.

````shell
uci set gluon.wireless.outdoor='1'
uci commit gluon
gluon-reconfigure
reboot
````

### set htmode

to increase the bandwith in Outdoor Mode, one can set the htmode to something else than HT20.
To do so first, find out possible htmodes using:

`iwinfo client0 htmodelist` or `iwinfo client1 htmodelist`

while the number behind is the MHz of channel width

```
 HT - 802.11n
VHT - 802.11ac
 HE - 802.11ax
```

Then one can set the htmode for the respective radio.
5GHz Wifi is not always radio1

````shell
uci set gluon.wireless.outdoor_radio1_htmode='VHT40'
uci commit gluon
gluon-reconfigure
reboot
````

> [!NOTE]
> The channel width of each band can also be configured as `channel_width` in the site.conf of the firmware.

# PoE passthrough

### activate

````shell
uci set system.poe_passthrough.value=1
uci commit system
/etc/init.d/gpio_switch restart
````

### deactivate
````shell
uci set system.poe_passthrough.value=0
uci commit system
/etc/init.d/gpio_switch restart
````

# Custom Update Safe Configuration

Network configurations and changed files are overwritten with every sysupgrade, to keep configurations, one can use the following hacks.
This is generally discouraged and a dedicated package should be used instead if possible for your modifications.

## Regular Jobs

To execute custom jobs regularly, you can add a micron.d job by adding a file to `/usr/lib/micron.d/yourfilename`.

To echo the current date to a custom logger every morning at 01:05 add the following file content:
```
5 1 * * * logger -s -t "date_topic" -p 5 "The Time is `date`"
```

As micron.d is much smaller than openwrt [cron](https://openwrt.org/docs/guide-user/base-system/cron) it does not support custom aliases like `@reboot` or `@daily`

## Execution on Boot

To execute a script on boot, the content can be added to `/etc/rc.local`. This can be used to make sure additional packages are installed or change other configurations.

You must be sure, that this is late enough, else, your config does not seem to work, as it is overwritten by the later init process.
In fact, `/etc/rc.local` is executed in `/etc/rc.d/S95done` which is directly running before `S96led`.

### Disable LEDs on boot

So to change the LED configuration, we should be after S96led. We can do this by creating a new file:
`/etc/rc.d/S97ledchange`

To disable all LEDs on boot, we can add the following content to `/etc/rc.d/S97ledoff`:

```
#!/bin/sh /etc/rc.common
START=97

for i in /sys/class/leds/*; do
	echo 0 > "$i"/brightness
done
/etc/init.d/led stop
logger -s -t "turnoff_led" -p 5 "leds turned off"
```

of course, don't forget to set the executable bit:

`chmod +x /etc/rc.d/S97ledoff`

### Update proof way

while the above is quite neat, it is not update-safe if not part of a package.
To turn the lights off in an update safe way, we can only use the `/etc/rc.local` file.

We can let something run in a background with it using:

`sh -c "sleep 10 && echo 0 > /sys/class/leds/white:status/brightness" &`

This turns the led off in the background correctly and persists during sysupgrades

## Install SNMP

To add SNMP in a update-proof way, you can add adjust the
`/etc/config/snmpd` according to your expectations. This file is generally not touched during updates.
Now add the following to `/etc/rc.local` to make sure that the snmp service exists and is installed:

```bash
sh -c "sleep 240 && opkg update && opkg install snmpd && service restart snmpd" &
exit 0
```

This does not only look like a dirty hack, but can be quite useful to reduce manual maintenance.

# Device specific

## TP-Link CPE 210/510/...

### WAN-LAN Bridge
````shell
uci set network.client.ifname='bat0'              # remove eth0.2 from client net
uci delete network.@switch_vlan[1]                # delete VLAN 2
uci set network.@switch_vlan[0].ports='0t 4 5'    # set VLAN 1 to Port 4 (LAN)
uci commit network
/etc/init.d/network restart
````

## Ubiquiti

### Transmit power on Ubiquiti devices

There is a bug in the current (2015/01) OpenWRT Barrier Breaker which prevents to factor in the antenna gain for transmission power setting. This is still existant in Chaos Calmer (Gluon 2016.1). Therefore your device will actually transmit with higher power than advertised in the web-UI. This is a) usually illegal and b) while clients may receive a great signal they will most likely be unable to answer. To prevent this we lower the power manually.

#### Nanostation

````shell
uci set wireless.radio0.txpower=9
uci commit wireless
wifi
````

#### Nanostation M2 **loco**

````shell
uci set wireless.radio0.txpower=12
uci commit wireless
wifi
````

you can check the currently set transmit power with:

````shell
iwinfo client0 txpower
````

### Nanostation webinterface inside the Freifunk network

The NanoStation and other Point-to-Point accesspoints usually have only one network interface. If you use these PtP links for batman-adv traffic, you lose the ability to access the web interface .

> [!WARNING]
> If you connect two Gluon Routers with VLAN10 on br-client using WAN you'll get a loop. You have been warned...

Tha WAN Interface must not be behind a vswitch

If
````shell
cat /lib/gluon/core/sysconfig/wan_ifname
````
shows for example `eth1.4` VLAN tagging is not possible

Settings for Nanostation: [here](https://i.imgur.com/wfamB7C.png)

````shell
uci set network.client.ifname="$(cat /lib/gluon/core/sysconfig/lan_ifname) bat0 $(cat /lib/gluon/core/sysconfig/wan_ifname).10"
uci commit network
/etc/init.d/network restart
````

## X86

### Change the OpenWrt keyboard layout

Only helpful on targets (eg. x86, kvm) that have a direct keyboard interface (usb/ps2 etc.). Gluon being OpenWrt based by default only sports the US keyboard layout which makes using eg. a German keyboard a tedious task.

For this to work you have to explicitely enable the busybox applet `loadkmap` during gluon build time. You can do that eg. in _GLUON_DIR/include/config_ or more target specific in _GLUON_DIR/targets/&lt;profile&gt;/config_ (if you don't want the applet in all profiles). add

````shell
CONFIG_BUSYBOX_CONFIG_LOADKMAP=y
````

When the `loadkmap` applet is available in your Gluon build you can load keymaps like this

````shell
loadkmap < /usr/share/keymaps/i386/qwertz/de-latin1-nodeadkeys.bmap
````

A readymade package of binary keymaps (the format expected by busybox, converted from the Debian keymaps package) can be downloaded [here](https://github.com/edeso/busybox-keymaps/raw/master/busybox-keymaps.tgz) .
The whole package is 1.1MB in size, so you might want to copy only selected maps to your box if you are constrained for space. Placing the maps into /usr/share/keymaps/ would be good style but is not necessarily needed.

# Additional links
 * A German reference can be found at [freifunk.net](https://wiki.freifunk.net/Konsole#Auf_der_Kommandozeile)
