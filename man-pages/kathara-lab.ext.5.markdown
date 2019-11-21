
kathara-lab.ext(5) -- Lab external networks file
=============================================

## DESCRIPTION

This feature allows Kathara to outsource collision domains to external networks by sending network traffic created by devices to the host's physical interfaces.

It is possible to separate traffic of different collision domains using VLANs. Many sub-interfaces, one for each VLAN tag used, of a physical network interface are created to separate the various domains.

This feature is only available on Linux platforms and need root permissions to be used.

## SYNTAX

It is necessary to write a configuration file named lab.ext, with the following syntax: 

	collision_domain physical_interface.VLAN_ID

Each line requires two parameters: collision domain and physical network interface on which traffic is sent.

Optionally, the second parameter can have a syntax like: `physical_interface.VLAN_ID`. In this way, the traffic of the specified collision domain will be tagged with the specified VLAN ID. It is also possible to use the same physical network interface to generate different sub-interfaces, each one with a different VLAN ID.

Lines starting with a hash character (`#`) are assumed to be comments and simply ignored.

VLAN ID 0 and 4095 are reserved and can not be used.

** Keep in mind that these operations could damage your network if performed incorrectly. Use them with caution. **

## EXAMPLE

		# Collision domain A, on interface enp9s0
		A enp9s0
		# Collision domain A, on interface enp9s0 with VLAN ID = 20
		B enp9s0.20
		# Collision domain C, on interface eth1 with VLAN ID = 4001
		C eth1.4001
  
Example of a `lab.ext`(5) file.

## REPORTING BUGS

Report bugs opening an issue on the [official GitHub repository](https://github.com/KatharaFramework/Kathara) where the development and maintenance is primarily done.  
Issues which are security relevant should be disclosed privately to the [Kathara mailing list](mailto:contact@kathara.org). You do not have to be subscribed to the list to send a message there.  
When reporting a bug, remember to write used commands, eventually attach your lab, and include the output of `kathara-check`(1) in order to make possible to reproduce the bug.

## AUTHORS

Kathara was born from Netkit. Its first version was developed by Gaetano Bonofiglio and Veronica Iovinella. Currently it is mantained by Lorenzo Ariemma and Mariano Scazzariello.

People involved also include:

+  Giuseppe Di Battista
+  Gabriele Lospoto
+  Maurizio Patrignani
+  Maurizio Pizzonia
+  Massimo Rimondini

## COPYRIGHT

Copyright © 2017-2019 License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>.  
This is free software: you are free to change and redistribute it. There is NO WARRANTY, to the extent permitted by law.


## SEE ALSO

`kathara`(1), `kathara-lstart`(1), [Kathara official site](http://www.kathara.org)

[DESCRIPTION]: #DESCRIPTION "DESCRIPTION"
[SYNTAX]: #SYNTAX "SYNTAX"
[EXAMPLE]: #EXAMPLE "EXAMPLE"
[REPORTING BUGS]: #REPORTING-BUGS "REPORTING BUGS"
[AUTHORS]: #AUTHORS "AUTHORS"
[COPYRIGHT]: #COPYRIGHT "COPYRIGHT"
[SEE ALSO]: #SEE-ALSO "SEE ALSO"


[kathara(1)]: kathara.1.html
[kathara-vstart(1)]: kathara-vstart.1.html
[kathara-vclean(1)]: kathara-vclean.1.html
[kathara-vconfig(1)]: kathara-vconfig.1.html
[kathara-lstart(1)]: kathara-lstart.1.html
[kathara-lclean(1)]: kathara-lclean.1.html
[kathara-linfo(1)]: kathara-linfo.1.html
[kathara-lrestart(1)]: kathara-lrestart.1.html
[kathara-ltest(1)]: kathara-ltest.1.html
[kathara-connect(1)]: kathara-connect.1.html
[kathara-wipe(1)]: kathara-wipe.1.html
[kathara-list(1)]: kathara-list.1.html
[kathara-settings(1)]: kathara-settings.1.html
[kathara-check(1)]: kathara-check.1.html
[kathara.conf(5)]: kathara.conf.5.html
[kathara-lab.conf(5)]: kathara-lab.conf.5.html
[kathara-lab.dep(5)]: kathara-lab.dep.5.html
[kathara-lab.ext(5)]: kathara-lab.ext.5.html
[kathara-lab-dirs(7)]: kathara-lab-dirs.7.html
[ping(1)]: https://man.cx/ping(1)
[traceroute(1)]: https://man.cx/traceroute(1)
[tcpdump(1)]: https://man.cx/tcpdump(1)
[iptables(8)]: https://man.cx/iptables(8)
[signal(7)]: https://man.cx/signal(7)
[gnome-terminal(1)]: https://man.cx/gnome-terminal(1)
[bash(1)]: https://man.cx/bash(1)
[-]: -.html
