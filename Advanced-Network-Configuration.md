Starting with Gluon v2022.1 `/etc/config/network` is regenerated on every `gluon-reconfigure` (at least run during every upgrade).

Configuration has to be done via the `gluon` config (stored the `/etc/config/gluon` file).

Some infos can be found in the docs: [Wired mesh - Commandline](https://gluon.readthedocs.io/en/latest/features/wired-mesh.html#commandline)


## Switch Types

Depending on the Switch Type there are diffrent degrees of freedom for configuring network interfaces.

You can see the type your device uses by calling `gluon-info` and looking for the `Switch type` value.

**DSA**: Switch Logic is hidden and every physical port is it's own logical interface. Allows for a high degree of flexibility.  
**swconfig**: Old way of doing switch configuration. No option to permanently alter the default port config. Port roles can be switched.  
**none**: No managable switch chip. Can mean that there is an unmanaged switch or all network ports have their own phy (seperate network cards).

Caveat: Gluon v2023.2.3 and below report `none` instead of `swconfig` (see [#3309](https://github.com/freifunk-gluon/gluon/pull/3309)).

What you want is either a device with DSA or only physical PHYs.

## Configure DSA Interfaces

