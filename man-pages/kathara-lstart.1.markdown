
kathara-lstart(1) -- Start a Kathara lab
=============================================

## SYNOPSIS

`kathara lstart`
>           [`-h`] [`-n` | `-t`] [`-d` <var>DIRECTORY</var>] [`-F`] [`-l`]  
>           [`-o` [<var>OPTION</var> [<var>OPTION</var> ...]]] [`--xterm` <var>XTERM</var>] [`--print`]  
>           [`-H`] [`-S`]  
>           [<var>DEVICE_NAME</var> [<var>DEVICE_NAME</var> ...]]


## DESCRIPTION

In order to ease setting up complex network with Kathara it is possible to completely describe it into special configuration files, creating a so-called **lab**. The lab can be started with a single command as if it were a virtual network 'laboratory'.

Start a set of devices that are part of a Kathara lab and configures them according to the parameters contained in the lab description.
By default, all the devices that make up the lab are started. If a list of <var>DEVICE_NAME</var>s is provided, then only devices with a matching name and that are part of the lab are started.

The configuration of a Kathara lab consists of some files described in `kathara-lab.conf`(5), `kathara-lab.dep`(5), `kathara-lab.ext`(5) and directories whose names, locations and contents are described in `kathara-lab-dirs`(7).

`kathara-lab.ext`(5) is only available on Linux platforms and need root permissions to be used. In addition, terminals are not open automatically when this file is present. To connect to a device, use `kathara-connect`(1).

## OPTIONS

* `-h`, `--help`:
    Show a help message and exit.

* `--noterminals`:
    Start the lab devices without opening terminal windows.

    Override the default setting specified in `kathara.conf`(5) file.

* `-t`, `--terminals`:
    Start the lab devices opening their terminal windows.

    Override the default setting specified in `kathara.conf`(5) file.

* `-d` <var>DIRECTORY</var>, `--directory` <var>DIRECTORY</var>:
    Specify the folder containing the lab.

    Start the Kathara lab that is located inside <var>DIRECTORY</var>.  
    If no `-d` option is provided, assume the lab is located in the current directory.

* `-F`, `--force-lab`:
    Force the lab to start without a lab.conf or lab.dep file.

    As a native behaviour, Kathara starts a device for each directory that it finds in a designated path, by default the current directory. In order to prevent the user from accidentally starting random devices from a directory that does not contain a lab, lstart requires the presence of the `kathara-lab.conf`(5) file in the affected directory. If this file is not required for your setting, and you still want to launch your lab without creating it, you can use this option to force Kathara starting a lab in the affected directory.

* `-l`, `--list`:
    Show information about running devices after the lab has been started.

* `-o` [<var>OPTION</var> [<var>OPTION</var> ...]], `--pass` [<var>OPTION</var> [<var>OPTION</var> ...]]:
    Apply options to all devices of a lab during startup.

    Should be a list of double quoted strings, like `--pass "mem=64m" "image=kathara/netkit_base"`.

* `--xterm` <var>XTERM</var>:
    Set a different terminal emulator application (Unix only).

    As an example: `gnome-terminal`(1). Override the default setting specified in `kathara.conf`(5) file. This option is ignored if used in conjunction with `--noterminals` or if `open_terminals` is set to false.

* `--print`:
    Open the lab.conf file and check if it is correct (dry run).

* `-H`, `--no-hosthome`:
    `/hosthome` dir will not be mounted inside the device.

    By default, the home directory of the current user is made available for reading/writing inside the device under the special directory `/hosthome`. This option disables this behaviour, thus not making the host filesystem accessible from inside the device. Override the default setting specified in `kathara.conf`(5) file.

* `-S`, `--no-shared`:
    `/shared` dir will not be mounted inside the device.

    By default, the "shared" directory inside the lab folder is made available for reading/writing inside the device under the special directory `/shared`. This option disables this behaviour, thus not making the host filesystem accessible from inside the device. Override the default setting specified in `kathara.conf`(5) file.

* `DEVICE_NAME`:
    A list of device names. Instead of starting the whole lab, only specified devices are started.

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

`kathara`(1), `kathara-lclean`(1), `kathara-lrestart`(1), `kathara-ltest`(1), `kathara-linfo`(1), `kathara-lab.conf`(5), `kathara-lab.dep`(5), `kathara-lab.ext`(5)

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
