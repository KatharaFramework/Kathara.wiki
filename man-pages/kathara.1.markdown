kathara(1) --  A network emulation tool
=============================================

## SYNOPSIS

`kathara` <var>command</var> [<var>args</var>]

## DESCRIPTION

Implementation of the notorious [Netkit](https://github.com/maxonthegit/netkit-core) using Python and Docker. 10 times faster than Netkit and more than 100 times lighter, allows easy configuration and deploy of arbitrary virtual networks with SDN, NFV and traditional routing protocols. 

Kathara comes with **P4**, **OpenVSwitch**, **Quagga**, **Bind**, and more, but can also be extended with your own container images. 

Thanks to Docker, the framework has the performances to run in production and our images can emulate most network equipments.

## KATHARA COMMANDS

The possible kathara command are:

* `kathara-vstart`(1):
	Start a new Kathara machine. Thanks to Docker, the framework has the performances to run in production and our images can emulate most network equipments. Thanks to Docker, the framework has the performances to run in production and our images can emulate most network equipments.

* `kathara-vclean`(1)
	Cleanup Kathara processes and configurations

* `kathara-vconfig`(1)
	Attach network interfaces to running Kathara machines

* `kathara-lstart`(1)
	Start a Kathara lab

* `kathara-lclean`(1)
	Stop and clean a Kathara lab

* `kathara-linfo`(1)
	Show information about a Kathara lab

* `kathara-lrestart`(1)
	Restart a Kathara lab

* `kathara-ltest`(1)
	Test a Kathara lab

* `kathara-connect`(1)
	Connect to a Kathara machine

* `kathara-wipe`(1)
	Delete all Kathara machines and links, optionally delete also settings

* `kathara-list`(1)
    Show all running Kathara machines

* `kathara-settings`(1)
    Show and edit setting

* `kathara-check`(1)
    Check your system environment

## FILES

Kathara stores its default configuration settings inside a file named `kathara.conf`. This file is placed in the `~/.config` folder. If it is not existent at first run Kathara will create it with default settings. See kathara.conf(5) for information about the location of this file and a description of its format.

## BUGS

Report bugs opening an issue on the [offial GitHub repository](https://github.com/KatharaFramework/Kathara) where the development and maintenance is primarily done.
If you want to contact in private the mantainers please write to the [Kathara mailing list](mailto:contact@kathara.org). You do not have to be subscribed to the list to send a message there.

## AUTHORS

Kathara was born from a redesign of NetKIT. In its first version was developed by Gaetano Bonofiglio and Veronica Iovinella. Currently is mantained by Lorenzo Ariemma and Mariano Scazzariello.

People involved across time also include:

+  Giuseppe Di Battista
+  Maurizio Patrignani
+  Maurizio Pizzonia
+  Massimo Rimondini
+  Gabriele Lospoto

## COPYRIGHT

Copyright © 2017-2019 License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it. There is NO WARRANTY, to the extent permitted by law.

## SEE ALSO

`kathara-lab.conf`(5), `kathara-lab.dep`(5), `kathara.conf`(5), [Kathara official site](http://www.kathara.org)


[SYNOPSIS]: #SYNOPSIS "SYNOPSIS"
[DESCRIPTION]: #DESCRIPTION "DESCRIPTION"
[KATHARA COMMANDS]: #KATHARA-COMMANDS "KATHARA COMMANDS"
[FILES]: #FILES "FILES"
[BUGS]: #BUGS "BUGS"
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
