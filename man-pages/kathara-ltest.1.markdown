
kathara-ltest(1) -- Test a Kathara lab
=============================================

## SYNOPSIS

`kathara ltest`  
>           [`-h`] [`-d` <var>DIRECTORY</var>] [`-R`] [`--wait` <var>MINUTES</var>]  
>           [--verify {builtin,user,both}]


## DESCRIPTION

Tool for retrieving and saving information about the state of running devices inside a Kathara lab. These information can then be distributed with the lab itself, so that users can easily test whether the lab still behaves in the expected way when it is being launched on a different host.

Takes care of launching the lab in a test mode, running an ad-hoc set of scripts on devices, and storing their output on the host filesystem. If the test is being run for the first time, creates a signature of the test results that is used as a fingerprint of a correctly behaving lab. 

When `ltest` is run with the `--verify` option, test results are compared with the signature to check that the lab still behaves as expected. After running the test, the lab is then automatically stopped.

A directory `lab-path/_test` is created inside and the results of the test are stored inside it. Any existing results of previous tests are overwritten. Subdirectory `lab-path/_test/signature` and `lab-path/_test/results` will contain the signature of the lab test and the outcome of the last executed test, respectively.

**NOTE**: `ltest` runs devices without a terminal window. Therefore, no window will pop up and no output will be shown during a test.

## OPTIONS

* `-h`, `--help`:
    Show an help message and exit.

* `-d` <var>DIRECTORY</var>, `--directory` <var>DIRECTORY</var>:
    Specify the folder containing the lab.

    If no `-d` option is provided, assume the lab is located in the current directory.

* `-R`, `--rebuild-signature`:
    Force generating a new signature for the lab, even if one already exists. Overwrites any existing signature.

* `--wait` <var>MINUTES</var>:
    Minutes to wait from lab startup before running the tests (can be a decimal number).

* `--verify` {builtin,user,both}:
    Compares current lab state with stored signature.

    After a signature has been generated, the outcome of any following tests is compared with information in the signature. Possible values are as follows:

    + **user**: consider only user-defined test scripts. 
    + **builtin**: consider only predefined built-in tests. 
    + **both**: consider both kinds of test scripts (i.e., takes into account the built-in test even when a user-defined test exists for a certain device).

## HOW TO PERFORM A TEST

A Kathara test consists of two kinds of scripts: **builtin** and **user**.

The builtin script cannot be changed by the user. It runs some commands inside the device in order to store the state of its network interfaces, routing table, listening TCP and UDP ports, and running processes.

The output of the builtin script is saved into `lab-path/_test/results/device.builtin`, where `device` is the name of the device the test has been performed on. The file format for the output of the builtin test is JSON. The content of each JSON key is the output of a specific command. The following list describes both the keys and the corresponding commands:

    {
        "interfaces": (essentially) the output of `ip -j addr show`,
        "route": (essentially) the output of `ip -j route show`,
        "listening_ports": (essentially) the output of `netstat -tuwln`,
        "processes": (essentially) the output of `ps -e -o command`
    }

The user script may be used to customize the test procedure. In particular, it can be used to dump information that are defined by a user through a personal script.

`ltest` reads the user test script for a device from `lab-path/_test/device.test` and writes the output to `lab-path/_test/results/device.user`. Remember that the user test script is executed using the `device_shell` shell specified in `kathara.conf`(5) file.

Notice: every time you launch `ltest` with `--verify` any existing output of previous tests is overwritten. Hence, remember to move output files elsewhere before performing other instances of the test.

## RETURN VALUE

`ltest` has a zero return value if and only if the test completed successfully or a new signature has been generated.

## FILES

* `lab-path/_test/device.test`:
    This is an executable script created by the user. Actually, it can be any kind of executable file (i.e., binary files are allowed as well) and, in case it is a script, it can be written in any scripting language supported by the `device_shell` shell specified in `kathara.conf`(5) file.

* `lab-path/_test/results/device.builtin`:
    This file contains the output of the execution of the builtin test operations.

* `lab-path/_test/results/device.user`:
    This file contains the output of the execution of `lab-path/_test/device.test`.

* `lab-path/_test/results/device.diff`:
    This file contains differences between signature and executed test (both for builtin and user tests).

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

`kathara`(1), `kathara-lstart`(1), `kathara.conf`(5), `kathara-lab.conf`(5)

[SYNOPSIS]: #SYNOPSIS "SYNOPSIS"
[DESCRIPTION]: #DESCRIPTION "DESCRIPTION"
[OPTIONS]: #OPTIONS "OPTIONS"
[HOW TO PERFORM A TEST]: #HOW-TO-PERFORM-A-TEST "HOW TO PERFORM A TEST"
[RETURN VALUE]: #RETURN-VALUE "RETURN VALUE"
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
