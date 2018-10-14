* Install [Docker](https://www.docker.com/) from [here](https://www.docker.com/community-edition#/download) or [here](https://download.docker.com).
* Install Python 2.x (e.g. 2.7 and NOT 3.6). You can get it from [here](https://www.python.org/downloads).
* (suggested) Install [XQuartz](https://www.xquartz.org/) to get **xterm** terminal emulator, that is used by default. You can also specify a different terminal emulator by using the `--xterm=...` command parameter while starting a network node or a lab. It is also possible to avoid opening new terminals at all by using `--noterminals`.
* Download all the files to a directory of your choice (from a [release](https://github.com/KatharaFramework/Kathara/releases) or `git clone https://github.com/KatharaFramework/Kathara.git`). 
* Add the environment variable `NETKIT_HOME` to your system _pointing to the **bin** folder_:
  * `export NETKIT_HOME=/Users/<YOUR_USER_HOME>/kathara/bin` (you can also do this permanently by adding it to `~/.bash_profile` by executing `echo "export NETKIT_HOME=/Users/<YOUR_USER_HOME>/kathara/bin" >> ~/.bashrc`).
* Run the installer:
  * `$NETKIT_HOME/install --admin` [optionally `--p4` to pre-download the P4 image]. Ignore any warning related to user groups and please be aware that `--admin` is mandatory on Mac and you also don't need a wrapper since Docker works from inside an hypervisor. There is also no need to share drives, since the user folder is already shared with the hypervisor by default. 
* You can optionally add NETKIT_HOME to your PATH, but the `NETKIT_HOME` variable is still required.
  * `export PATH=$PATH:$NETKIT_HOME` (you can also do this permanently by adding it to `~/.bashrc` by executing `echo "export PATH=\$PATH:\$NETKIT_HOME" >> ~/.bashrc`).
* Remember to run Docker before using Kathará.

**Please note that Docker runs on MacOS inside virtual machine running Linux and managed by a proprietary hypervisor.**
