## br0: received packet on bat0 with own address as source address
### Explanation
The device `br0` complains, that it has seen packets from it's own mac address arrive on the bridge port `bat0`, the batman-adv mesh interface. This is likely caused by a loop in the client network.

### Recommendation
Check `batctl tg` for the mac address of `br0` and find out who originates the mac address in the mesh. Resolve the originators mac address through respondd data, for example through a `nodes.json` file.

### Example

```shell
# dmesg
[...]
[ 1877.476355] dom61-br: received packet on dom61-bat with own address as source address
[...]
# ip link show dev dom61-br
47: dom61-br: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether da:ff:61:00:02:04 brd ff:ff:ff:ff:ff:ff
# batctl -m dom61-bat tg | grep "da:ff:61:00:02:04"
 * da:ff:61:00:04:04   -1 [....] (  7) a6:fb:16:8d:c1:7b (  7) (0x3b6ea962)
```

The offender in this case was `a6:fb:16:8d:c1:7b`.

