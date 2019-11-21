
kathara.conf(5) -- Kathara configuration file
=============================================

## DESCRIPTION

This file is a JSON that contains information about the Kathara configuration. It also stores the default settings to be used when starting new devices. This file is placed in the `~/.config` folder. If it does not exist when Kathara is launched, it will be created with default settings.

Checks on the correctness of the configuration are performed each time a Kathara command is launched. So each value must always be a valid setting.

## CONFIGURATION PARAMETERS

* `image` (string):
    Default Docker image used when starting a device.

    Default to `kathara/quagga`.

* `manager_type` (string):
    Manager used to launch the lab.

    Default to `docker`.
	
* `terminal` (string):
	This parameter determines the terminal emulator application to be used for device terminals. The application must be correctly installed in the host system.

	Default to `/usr/bin/xterm`.

* `open_terminals` (boolean):
	This parameter determines if device terminal should be opened when starting it. 

	Default to `true`.

* `hosthome_mount` (boolean):
	This parameter specifies if the `/hosthome` dir will be mounted inside the device. The home directory of the current user is made available for reading/writing inside the device under the special directory `/hosthome`.  

	Default to `false`.

* `shared_mount` (boolean):
	This parameter specifies if the `/shared` dir will be mounted inside the device. The "shared" folder inside the lab folder is made available for reading/writing inside the device under the special directory `/shared`.  

	Default to `true`.

* `device_shell` (string):
	This parameter determines the shell to use inside the device. The application must be correctly installed in the Docker image used for the device. Possible examples are: bash, sh, fish, and so on.

	Default to `/bin/bash`.

* `net_prefix` (string):
	The prefix assigned to the network name when deployed.

	Default to `kathara`.

* `device_prefix` (string):
	The prefix assigned to the device name when deployed.

	Default to `kathara`.

* `debug_level` (string):
	Logging level of Kathara messages. Must be one of the following: CRITICAL, ERROR, WARNING, INFO or DEBUG.

	Default to `INFO`.

* `print_startup_log` (boolean):
	When opening a device terminal, print its startup log. This setting is ignored if `open_terminals` is `false`.

	Default to `true`.

* `last_checked` (double):
	Unix time (in milliseconds) of the last online check for Kathara updates. Each week, when the first Kathara command is launched, the system will check if the system and the default image are up-to-date.

	Default to `time of the file creation - one week`, so the check will always run after a fresh.
	

## EXAMPLE

		{
			"image": "kathara/quagga",
			"deployer_type": "docker",
			"terminal": "/usr/bin/xterm",
			"open_terminals": true,
			"hosthome_mount": true,
			"device_shell": "bash",
			"net_prefix": "kathara",
			"device_prefix": "kathara",
			"debug_level": "INFO",
			"print_startup_log": true,
			"last_checked": 1570724309.2402148
		}
  
Example of the default `kathara.conf`(5) file.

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

`kathara`(1), `kathara-vstart`(1), `kathara-lstart`(1), [Kathara official site](http://www.kathara.org)

[REPORTING BUGS]: #REPORTING-BUGS "REPORTING BUGS"
[AUTHORS]: #AUTHORS "AUTHORS"
[COPYRIGHT]: #COPYRIGHT "COPYRIGHT"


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
