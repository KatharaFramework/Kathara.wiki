
kathara-lab.conf(5) -- Lab configuration file
=============================================

## DESCRIPTION

The main lab configuration file. In this file you can specify the names of devices to be started, any option that should be used when launching them, and the topology of the network that connects them. Optionally, you can also provide some descriptive information for the lab, which will be displayed upon its startup. This file is not explicitly required, but running a lab without a lab.conf file is kind of useless...

This file is a list of `device[arg]=value` assignments, where `arg` can be an integer value or the name of an option (described below).

If `arg` is an integer value, then `value` is the name of the collision domain to which interface eth`arg` of device `device` must be connected (note that the name of the collision domain must not contain spaces (" "), commas (",") and dots ("."). For example, `pc1[0]=CD1` means that interface eth0 of device pc1 will be connected to collision domain CD1.

If `arg` is an option name, then `device` will be launched with option `arg` set to value `value`.

In order to establish a uniform convention, comment lines should always start with a hash character (`#`).

## MACHINE OPTIONS

* `image` (string):
    Docker image used for this device.

* `mem` (string):
    Set the amount of available RAM inside the device. If you set this option, the minimum allowed value is 4m (4 megabyte).

    This option takes a positive integer, followed by a suffix of "b", "k", "m", "g", to indicate bytes, kilobytes, megabytes, or gigabytes.

* `cpus` (float):
    Limit the amount of CPU available for this device.

    This option takes a positive float, ranging from 0 to max number of host logical CPUs. For instance, if the host device has two CPUs and you set `device[cpus]=1.5`, the container is guaranteed at most one and a half of the CPUs.

* `port` (string):
    Choose a TCP number to map to the internal port 3000 of the device.

* `bridged` (boolean):
    Connect the device to the host network by adding an additional network interface. This interface will be connected to the host network through a NAT connection.

* `exec` (string):
    Run a specific shell command inside the device during the startup phase.

## LAB META INFORMATION

It is also possible to provide descriptive information about a lab by using one of the following special assignments:

+ LAB_DESCRIPTION=string (a brief description of the purpose of the lab)
+ LAB_VERSION=string (the version of the lab)
+ LAB_AUTHOR=string (people who have written the lab)
+ LAB_EMAIL=string (contacts of lab authors)
+ LAB_WEB=string (useful web reources related to the lab)

## EXAMPLE

		LAB_DESCRIPTION="A simple example of lab.conf"
		LAB_VERSION=1.0
		LAB_AUTHOR="Kathara Authors"
		LAB_EMAIL=contact@kathara.org
		LAB_WEB=http://www.kathara.org/

		r1[0]="A"
		r1[1]="B"
		r1[port]=32000
		r1[image]="namespace/image_name"

		r2[0]="C"
		r2[1]="B"
		r2[exec]="echo Hi"

		pc1[0]="A"
		pc1[bridged]=true

		pc2[0]="C"
		pc2[mem]=128m
  
Example of a `lab.conf`(5) file.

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
[MACHINE OPTIONS]: #MACHINE-OPTIONS "MACHINE OPTIONS"
[LAB META INFORMATION]: #LAB-META-INFORMATION "LAB META INFORMATION"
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
