## Prerequesities

### The computers

#### OS
The Operating system needs to support the Hibernate-mode. (S3 / S4) to allow that the computers can be fired up via network.
See <a href="https://en.wikipedia.org/wiki/Hibernation_(computing)">Hibernation at wikipedia</a>.

#### BIOS
If your OS doesn't allow to activate hibernation, please ensure that WoL is enabled within your BIOS settings.

#### NIC
Very seldom it might happen, that OS and BIOS have WoL active, but it still doesn't work. Please check the settings of your network interface card (NIC) as well. See https://www.cnetsys.com/how-to-enable-wake-on-lan-wol-windows-7.

#### Firewall
The Firewall on your computers to start needs to allow inbound connections on UDP Port 9 via an appropriate inbound-rule.

### The routers
In some network constellation it occurs that the script doesn't work even after correct configuration of the other prerequesities.
In this cases we recommend to check your LAN routers if they are setup correctly as well. Some routers don't forward the WoL magic-packets by default. Please ensure this feature is active at the routers.
