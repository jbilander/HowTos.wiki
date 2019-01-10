### How to mod and install a router into your 1U server accessing IPMI through VPN
(and power the router from the motherboards 5V stand-by jst connector)

This guide will show you how to install a router card in a 1U Supermicro-server and power it from the 5V stand-by power of the machine with a little mod that I did, we will also set up the router with VPN and have the dedicated IPMI interface of the machine connected to the LAN of the router so that we can access the IPMI BMC from our browser client securely through VPN.

<a href="images/howto_zfs/Setup_GL-AR750S_pic1.jpg">
<img src="images/howto_zfs/Setup_GL-AR750S_pic1.jpg" width="189" height="252">
</a><p>
Supermicro motherboard with legacy stand-by 5V, 2-3 ampere output, WOL (Wake-On LAN) connector (jstby1).

