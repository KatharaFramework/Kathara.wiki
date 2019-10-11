kathara-lstart(1) --  Start a Kathara lab
=============================================

## SYNOPSIS

`kathara lstart` [-h] [-n | -t] [-d DIRECTORY] [-F] [-l]  
    [-o [OPTIONS [OPTIONS ...]]] [--xterm XTERM] [--print]  
    [-H] [-c COUNTER]  
    [machine_name [machine_name ...]]


## DESCRIPTION

In order to ease setting up complex network experiences with Kathara it is possible to completely describe them into special configuration files, so that the experience can later be started with a single command as if it were a virtual network 'laboratory'.

The `lstart` command can be used to achieve this purpose. In particular, it starts a set of virtual machines that are part of a Kathara lab and configures them according to the parameters contained in the lab description.
By default, all the virtual machines that make up the lab are started. If a list of machine_names is provided, then only virtual machines with a matching name and that are part of the lab are started.

The configuration of a Kathara lab consists of some files and directories whose names, locations and contents are described in the section below.

## OPTIONS

* `-h`, `--help`  
    Show an help message and exit.

* `-n`, `--noterminals`  
    Start the lab without opening terminal windows.

* `-t`, `--terminals`  
    Start the lab opening terminal windows.

* `-d` DIRECTORY, `--directory` DIRECTORY  
    Specify the folder containing the lab.

    Start the Kathara lab that is located inside DIRECTORY. If no `-d` option is provided, lstart assumes that the lab is located in the current directory.

* `-F`, `--force-lab`  
    Force the lab to start without a lab.conf or lab.dep file.

    As a native behaviour, Kathara starts a virtual machine for each directory that it finds in a designed path, by default the current directory. In order to prevent the user from accidentally starting random machines from a directory that does not contain a lab, lstart requires the presence of at least a `kathara-lab.conf`(5) or a `kathara-lab.dep`(5) file in the affected directory. If these files are not required for your setting, and you still want to launch your lab without creating either one, you can use this option to convince Kathara that a certain directory is indeed a lab.
  
* `-l`, `--list`  
    Show a list of running machines after the lab has been started.

* `-o` [OPTIONS [OPTIONS ...]], `--pass` [OPTIONS [OPTIONS ...]]  
    Pass options to vstart. Options should be a list of double quoted strings, like '--pass "mem=64m" "image=kathara/netkit_base"'.

* `--xterm` XTERM  
    Set a different terminal emulator application (Unix only).

* `--print`  
    Open the lab.conf file and check if it is correct (dry run).

* `-H`, `--no-hosthome`  
    /hosthome dir will not be mounted inside the machine.

* `-c` COUNTER, `--counter` COUNTER  
    Start from a specific network counter (overrides whatever was previously initialized).

## REPORTING BUGS

Report bugs opening an issue on the [offial GitHub repository](https://github.com/KatharaFramework/Kathara) where the development and maintenance is primarily done.
If you want to contact the mantainers (in private) please write to the [Kathara mailing list](mailto:contact@kathara.org). You do not have to be subscribed to the list to send a message there.

## AUTHORS

Kathara was born from a redesign of Netkit. Its first version was developed by Gaetano Bonofiglio and Veronica Iovinella. Currently is mantained by Lorenzo Ariemma and Mariano Scazzariello.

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

`kathara-lclean`(1), `kathara-lrestart`(1), `kathara-linfo`(1), `kathara-lab.conf`(5), `kathara-lab.dep`(5)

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
