### How to mod and install a router into your 1U server accessing IPMI through VPN
(and power the router from the motherboards +5V stand-by jst connector)

This guide will show you how to install a router card in a 1U Supermicro-server and power it from the +5V stand-by power of the machine with a little mod that I did, we will also set up the router with VPN and have the dedicated IPMI interface of the machine connected to the LAN of the router so that we can access the IPMI BMC from our browser client securely through VPN.

<a href="images/howto_router/Setup_GL-AR750S_pic1.jpg">
<img src="images/howto_router/Setup_GL-AR750S_pic1.jpg" width="189" height="252">
</a><p>
Supermicro motherboard with legacy stand-by +5V, 2-3 ampere output, WOL (Wake-On LAN) connector (jstby1).

The nice thing with using the legacy +5V stand-by WOL (Wake On Lan) connector on the motherboard is that if the server goes down and is unreachable through normal SSH we can still access the IPMI interface through VPN since the router is powered independently and delivers power even though the machine is turned off. The machine only needs the power cord connected for the stand-by connector to deliver +5V to the router. Checking the specs of my motherboard the stand-by connector can deliver 2-3 amps which is more than enough for powering the router I've got for this mod, (+5V 2-amps).

Please note, this setup is not for someone having a whole serverfarm to administer, but for someone having a single 1U-server at a co-location site who doesn't want to pay extra for hosting an external firewall/router. Physical rack space is typically charged by number of Units you need in the cabinet. We will only need 1U with this solution.

This setup will make use of two public static IPs

* One public IP for the router's GbE WAN Port 
* One public IP for one of the internal GbE Ports of the Supermicro server.

<img src="images/howto_router/Setup_GL-AR750S_pic2.jpg" width="823" height="479">

