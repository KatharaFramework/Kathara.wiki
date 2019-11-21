
kathara-lclean(1) -- Stop a Kathara lab
=============================================

## SYNOPSIS

`kathara lclean` [`-h`] [`-d` <var>DIRECTORY</var>] [<var>DEVICE_NAME</var> [<var>DEVICE_NAME</var> ...]]

## DESCRIPTION

Gracefully shut down a running lab.
By default, stops all the devices of the lab. If a list of <var>DEVICE_NAME</var>s is provided, then only devices with a matching name and that are part of the lab will be halted. 

## OPTIONS

* `-h`, `--help`:
    Show an help message and exit.

* `-d` <var>DIRECTORY</var>, `--directory` <var>DIRECTORY</var>:
	Specify the folder containing the lab.

	Cleans the Kathara lab that is located inside <var>DIRECTORY</var>.  
	If no `-d` option is provided, assume the lab is located in the current directory.

* `DEVICE_NAME`:
    A list of device names. Instead of shutting down the whole lab, only specified devices are stopped.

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

`kathara`(1), `kathara-lstart`(1), `kathara-lrestart`(1), `kathara-linfo`(1), `kathara-lab.conf`(5), `kathara-lab.ext`(5)

[SYNOPSIS]: #SYNOPSIS "SYNOPSIS"
[DESCRIPTION]: #DESCRIPTION "DESCRIPTION"
[OPTIONS]: #OPTIONS "OPTIONS"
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
