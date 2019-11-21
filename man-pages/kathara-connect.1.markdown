
kathara-connect(1) -- Connect to a Kathara device
=============================================

## SYNOPSIS

`kathara connect`
>	[`-h`] [`-d` <var>DIRECTORY</var> | `-v`]
>	[`--shell` <var>SHELL</var>] [`-l`]
>	<var>DEVICE_NAME</var>

## DESCRIPTION

Open a shell in device DEVICE_NAME.

## OPTIONS

* `-h`, `--help`:
    Show an help message and exit.

* `-d` <var>DIRECTORY</var>, `--directory` <var>DIRECTORY</var>:
    Specify the folder containing the lab.

    Connect to a Kathara device belonging to a lab that is located inside DIRECTORY.  
	If no `-d` option is provided, assume the lab is located in the current directory.
	This option cannot be used in conjuction with `-v` or `--vdevice`.

* `-v`, `--vdevice`:
	The device has been started with vstart command.

	This option cannot be used in conjuction with `-d` or `--directory`.

* `--shell` <var>SHELL</var>:
    Set the shell (sh, bash, etc.) that should be used inside the device.

    As an example: `bash`(1). Override the default setting specified in `kathara.conf`(5) file.

* `-l`, `--logs`:
    Print device startup logs before launching the shell.

    By default it does not print the startup logs, this behaviour is not customizable by the user.

* `<var>DEVICE_NAME</var>:
    Name of the device to connect to.


## EXAMPLES

	kathara connect -v pc1

Connects to a device called `pc1`, started with `kathara-vstart`(1).

	kathara connect as1r1

Connects to a device called `as1r1` belonging to a lab located in current folder and started with `kathara-lstart`(1).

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

`kathara`(1), `kathara-vstart`(1), `kathara-lstart`(1)

[SYNOPSIS]: #SYNOPSIS "SYNOPSIS"
[DESCRIPTION]: #DESCRIPTION "DESCRIPTION"
[OPTIONS]: #OPTIONS "OPTIONS"
[EXAMPLES]: #EXAMPLES "EXAMPLES"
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
