
kathara(1) -- A network emulation tool
=============================================

## SYNOPSIS

`kathara` [`-h`] [`-v`] <var>command</var> [<var>args</var>]

## DESCRIPTION

Kathara is a network emulation tool.

It is an implementation of the notorious [Netkit](https://github.com/maxonthegit/netkit-core) using Python.  
Ten times faster than Netkit and more than 100 times lighter, the framework has the performances to run in production.

Within the Kathara environment each network device, called device, is implemented by a container, and each interconnection link is emulated by using a virtual network.

Each device can be configured to have an arbitrary number of (virtual) network interfaces.

By default, devices use a Docker Image which includes network oriented software such as routing daemons (RIP, OSPF, etc.), an HTTP server, firewalling utilities (`iptables`(8)), and diagnostic tools (`ping`(1), `traceroute`(1), `tcpdump`(1), etc.).  
By configuring the appropriate software, it is possible to emulate with a device a specific network device (e.g., a router).  
Other applications (such as SDN and P4) can be added using custom Docker Images.

Kathara provides two alternative interfaces to start and configure devices. A set of `v`-prefixed commands (vstart, vclean, vconfig), that allow to start and manage single devices while providing finegrained control on their configuration; and a set of `l`-prefixed commands (lstart, lclean, linfo, lrestart, ltest), that ease setting up preconfigured network laboratories consisting of several devices.

Kathara also provides a set of global commands (connect, info, wipe, settings, check).

## KATHARA COMMANDS

The possible kathara commands are:

* `kathara-vstart`(1):
    Start a new Kathara device

* `kathara-vclean`(1):
    Stop a single Kathara device

* `kathara-vconfig`(1):
    Attach network interfaces to a running Kathara device

* `kathara-lstart`(1):
    Start a Kathara lab

* `kathara-lclean`(1):
    Stop a Kathara lab

* `kathara-linfo`(1):
    Show information about a Kathara lab

* `kathara-lrestart`(1):
    Restart a Kathara lab

* `kathara-ltest`(1):
    Test a Kathara lab

* `kathara-connect`(1):
    Connect to a Kathara device

* `kathara-wipe`(1):
    Delete all Kathara devices and links, optionally also delete settings

* `kathara-list`(1):
    Show all running Kathara devices

* `kathara-settings`(1):
    Show and edit settings

* `kathara-check`(1):
    Check your system environment

## FILES

Kathara stores its default configuration settings inside a file named `kathara.conf`. This file is placed in the `~/.config` folder. If it does not exist when Kathara is launched, it will be created with default settings. See `kathara.conf`(5) for information about the location of this file and for a description of its format.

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

`kathara-lab.conf`(5), `kathara-lab.dep`(5), `kathara-lab.ext`(5), `kathara.conf`(5), [Kathara official site](http://www.kathara.org)


[SYNOPSIS]: #SYNOPSIS "SYNOPSIS"
[DESCRIPTION]: #DESCRIPTION "DESCRIPTION"
[KATHARA COMMANDS]: #KATHARA-COMMANDS "KATHARA COMMANDS"
[FILES]: #FILES "FILES"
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
