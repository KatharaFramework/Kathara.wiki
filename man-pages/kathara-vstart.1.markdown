
kathara-vstart(1) -- Start a new Kathara device
=============================================

## SYNOPSIS

`kathara vstart`
>           [`-h`] [`--noterminals` | `-t`] `-n` <var>DEVICE_NAME</var>  
>           [`--eth` <N\:CD> [<N\:CD> ...]]
>           [`-e` [<var>EXEC_COMMANDS</var> [<var>EXEC_COMMANDS</var> ...]]] [`--mem` <var>MEM</var>]  
>           [`--cpus` <var>CPUS</var>] [`-i` <var>IMAGE</var>] [`-H`] [`--xterm` <var>XTERM</var>] [`--print`]  
>           [`--bridged`] [`--port` <var>PORT</var>] [`--shell` <var>SHELL</var>]

## DESCRIPTION

Start a new device named DEVICE_NAME. Names of devices must be unique for each user. Yet, different users can run devices having the same name.

Without providing options, vstart starts a device whose configuration reflects the defaults stored inside the `kathara.conf`(5) file. The options described below can be used to adjust the features of a device upon starting it.

Notice: unless differently stated, command line arguments (DEVICE_NAME) and option arguments (e.g., names of collision domains) should not contain space characters. Not complying to this causes vstart to raise an error.

## OPTIONS

* `-h`, `--help`:
    Show a help message and exit.

* `--noterminals`:
    Start the device without opening a terminal window.  

    Overrides the default setting specified in `kathara.conf`(5) file.

* `-t`, `--terminals`:
    Start the device opening its terminal window.  

    Overrides the default setting specified in `kathara.conf`(5) file.

* `-n` <var>DEVICE_NAME</var>, `--name` <var>DEVICE_NAME</var>:
    Name of the device to be started.

* `--eth` <N\:CD> [<N\:CD> ...]:
    Set a specific interface on a collision domain.

    Equip the device with a network interface. `N` is a positive integer starting from 0.
    The network interface will be attached to a (virtual) collision domain whose name is `CD`. Attaching interfaces of different devices to the same collision domain allows them to exchange network traffic. <var>N</var> should be declared as a sequential number, starting from 0; if any intermediate number is missing an exception is raised.

* `-e` [<var>EXEC_COMMANDS</var> [<var>EXEC_COMMANDS</var> ...]], `--exec` [<var>EXEC_COMMANDS</var> [<var>EXEC_COMMANDS</var> ...]]:
    Execute a specific command in the device during startup.

    Run a specific command inside the device during the startup phase. <var>EXEC_COMMANDS</var> are shell commands executed with the shell defined in `--shell` or with the default shell defined in `kathara.conf`(5).

* `--mem` <var>MEM</var>:
    Limit the amount of RAM available for this device.

    Set the amount of available RAM inside the device to <var>MEM</var>. If it is not set, the device could use as much RAM as the Docker daemon can use. If you set this option, the minimum allowed value is 4m (4 megabyte).  
    This option takes a positive integer, followed by a suffix of "b", "k", "m", "g", to indicate bytes, kilobytes, megabytes, or gigabytes.

* `--cpus` <var>CPUS</var>:
    Limit the amount of CPU available for this device.

    Set the amount of available CPU inside the device to <var>CPUS</var>. If it is not set, the device could use as much CPU as the Docker daemon can use.  
    This option takes a positive float, ranging from 0 to the max number of logical CPUs of the host. For instance, if the host device has two CPUs and you set `--cpus` 1.5, the container is guaranteed at most one and a half of the CPUs.

* `-i` <var>IMAGE</var>, `--image` <var>IMAGE</var>:
    Run this device with a specific Docker Image.

    The specified Docker Image could be in the local repository or on the Docker Hub. Overrides the default setting specified in `kathara.conf`(5) file.

* `-H`, `--no-hosthome`:
    /hosthome dir will not be mounted inside the device.

    By default, the home directory of the current user is made available for reading/writing inside the device under the special directory `/hosthome`. This option disables this behaviour, thus not making the host filesystem accessible from inside the device. Overrides the default setting specified in `kathara.conf`(5) file.

* `--xterm` <var>XTERM</var>:
    Set a different terminal emulator application (Unix only).

    As an example: `gnome-terminal`(1). Overrides the default setting specified in `kathara.conf`(5) file. This option is ignored if used in conjunction with `--noterminals` or if `open_terminals` is set to false.

* `--print`:
    Check if the device parameters are correct (dry run).

* `--bridged`:
    Add a bridge interface to the device.

    Connect the device to the host network by adding an additional network interface (will be the last one). This interface will be connected to the host network through a NAT connection and will receive its IP configuration automatically via DHCP.

* `--port` <var>PORT</var>:
    Choose a TCP <var>PORT</var> number to map localhost port <var>PORT</var> to the internal port 3000 of the device.

* `--shell` <var>SHELL</var>:
    Set the shell (sh, bash, etc.) that should be used inside the device.

    The requested shell must be installed inside the device. Overrides the default setting specified in `kathara.conf`(5) file.

## EXAMPLES

    kathara vstart -n pc1

Start a new device named pc1.

    kathara vstart -n mypc1 -i my-image --mem 128m

Start a new device named mypc1. The device will run using local image `my-image` and will be equipped with 128 MB of RAM.

    kathara vstart -n producer --eth 0:A
    kathara vstart -n consumer --eth 0:A

Start two devices named producer and consumer, which will be able to exchange data with each other by using their network interfaces eth0. Such interfaces will have to be configured with an IP address before the communication can actually take place.

    kathara vstart -n router --bridged --eth 0:A

Start a new device named router. The device will have two network interfaces. Interface eth0 will be attached to the virtual collision domain named A and will have to be configured by hand inside the device (for example, by using ifconfig). Interface eth1 will be connected to the host network through a NAT connection.

    kathara vstart -n test --eth 0:A 1:B --print

Instead of actually starting a device, checks if the passed device parameters are correct.

    kathara vstart -n terminal_test --xterm gnome-terminal

Start a device named terminal_test which uses the gnome-terminal terminal.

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

`kathara`(1), `kathara-vclean`(1), `kathara-vconfig`(1), `kathara.conf`(5)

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
