
kathara-lab-dirs(7) -- Lab directory structure
=============================================

## DESCRIPTION

A generic lab directory `lab-path` should have the following structure.

* `lab-path/lab.conf`:
	See `kathara-lab.conf`(5)

* `lab-path/lab.dep`:
	See `kathara-lab.dep`(5)

* `lab-path/lab.ext`:
	See `kathara-lab.ext`(5)

* `lab-path/device/`:
	Each subdirectory inside `lab-path` represents a device to be started, whose name will be the same as the one of the subdirectory.

	Optionally, this subdirectory may contain files that you wish to copy inside the device filesystem. You can also put a full hierarchy of directories here. When organizing files inside `lab-path/device/`, think of it as if it were the root (`/`) directory of the device. For example, a file `lab-path/device/foo` will be copied into `/foo` inside the device.

* `lab-path/device.startup`:
	This file is a shell script that will be launched during the startup of the device. This file may be useful, for example, to automatically setup IP addresses for network interfaces. It is not required to assign this script the executable permission.

	Note that this script is executed by using the `device_shell` value specified in `kathara.conf`(5) as interpreter. If you would like to use a different interpreter, change it inside `kathara.conf`(5) or with `kathara-settings`(1).

* `lab-path/device.shutdown`:
	This file is a shell script that will be executed when the device is halted. It is not required to assign this script the executable permission. 

	Note that this script is executed by using the `device_shell` value specified in `kathara.conf`(5) as interpreter. If you would like to use a different interpreter, change it inside `kathara.conf`(5) or with `kathara-settings`(1).

* `lab-path/shared/`:
	This is a shared folder between the host and all the lab devices. This could be useful to transfer files between the host and a device or viceversa.

* `lab-path/shared.startup`
	This is a shell script that will be run on every device just before `lab-path/device.startup`. It is not required to assign this script the executable permission.

	Note that this script is executed by using the `device_shell` value specified in `kathara.conf`(5) as interpreter. If you would like to use a different interpreter, change it inside `kathara.conf`(5) or with `kathara-settings`(1).

* `lab-path/shared.shutdown`
	This is a shell script that will be run on every device just after `lab-path/device.shutdown`. It is not required to assign this script the executable permission.
	
	Note that this script is executed by using the `device_shell` value specified in `kathara.conf`(5) as interpreter. If you would like to use a different interpreter, change it inside `kathara.conf`(5) or with `kathara-settings`(1).

* `lab-path/_test/`
	This subdirectory contains information for performing a test of the lab. It may be automatically created by `kathara-ltest`(1) or may contain user created files describing customized tests. For more information about this directory, see `kathara-ltest`(1).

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
