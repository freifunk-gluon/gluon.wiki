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