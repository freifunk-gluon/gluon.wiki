This idea is based on the realization that not all configuration options have the same demands on security.

The idea is to allow the configuration of non-security-critical options via the nextnode address, while keeping the others in the original config-mode.


Things to change:

* Always enable mesh-vpn (remove the option in the config mode to deactivate)
* Move hostname configuration to nextnode page
* Move GPS configuration to nextnode page
* Move bandwidth limitation configuration to nextnode page
* Announce fastd public key via alfred (or alternatively, announce key servers via alfred and push to these)
* Enable setting a nextnode config password (to protect write access to GPS/bandwidth/hostname settings)
* After fhe initial flashing, always boot in general operating instead of config mode
* Enable resetting the nextnode config password in the config mode
* Remove Basic settings page from the config mode
* (Only allow setting nextnode config options via direct connection or via a direct neighbour)

Comments from jplitza (all contra ;) ):
* None of the current options requires changing after initial setup IMO, thus no need to make changing them simpler
* Setting a password is a bad, baaad idea:
 * There are too many passwords one has to keep track of out there anyway
 * So either people choose a weak password or a valuable password
 * Where do we get a certificate for the nextnode address? Without one, access to it will be insecure and the password (whether weak or valuable) can be sniffed easily (okay, HTTP Digest Auth would mitigate that issue partially: at least the password cannot be sniffed, but it's still MITM vulnerable)
* What will be the initial password? Or will the default be an open configuration page?
 * Bit of personal reason: I strongly advocated gluon in Bremen in favor of the Oldenburg-based firmware because it was "secure by default" whereas the Oldenburg one was "working by default" and got great support. Please don't break that!
* How is the announcement of keys via alfred going to work/help without VPN if no other node is in reach of wifi?
* How can you guarantee that the owner of a node is connected to his own node/the node he wants to configure when there are multiple nodes nearby? Wifi handoff is a bitch and you're almost never associated to the AP you think you are or want to be (YMMV).
* All in all, I like the idea of having a read-only status page and everything writeable being accessable only via cable very, very much.
* Maybe it would be an option to let the user set a password in "Advanced mode" during Config mode and then make such a webinterface available (along with an SSH server). I don't see why the regular user needs such an interface (see first bullet point)