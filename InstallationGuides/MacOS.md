Kathará depends on Docker and Python. If you already have them installed you can probably skip to step 3.

1. Install [Docker](https://www.docker.com/) from [here](https://www.docker.com/community-edition#/download).
2. Install Python (2.7 or 3.x).
    * You can get it from [here](https://www.python.org/downloads).
    * Keep in mind that Python 2.7 is deprecated and will reach its end on January 2020.
    * If you're using Python 2.7, you may also need to install the `ipaddress` lib (already installed in Python 3). The installer will try to do it by using `pip` by default if the library is not already installed. If you don't want to use `pip` (or if it doesn't work on your environment) feel free to do it using any other Python package manager. You can run the installer using the `--nopip` option (for more on this check step 6). To manually install using pip, activate your environment (or stay in the default one) and run `pip install ipaddress`. If the library is already found, the installer will automatically skip this part.
3. (suggested) Install [XQuartz](https://www.xquartz.org/) to get **xterm** terminal emulator, that is used by default. You can also specify a different terminal emulator by using the `--xterm=...` command parameter while starting a network node or a lab. It is also possible to avoid opening new terminals at all by using `--noterminals`. **NB: you need to reboot your system in order to use XQuartz.**
4. Download all the files to a directory of your choice (from a [release](https://github.com/KatharaFramework/Kathara/releases) or `git clone https://github.com/KatharaFramework/Kathara.git`). 
5. Add the environment variable `NETKIT_HOME` to your system _pointing to the **bin** folder_:
    * `export NETKIT_HOME=/Users/<YOUR_USER_HOME>/kathara/bin` (you can also do this permanently by adding it to `~/.bash_profile` by executing `echo "export NETKIT_HOME=/Users/<YOUR_USER_HOME>/kathara/bin" >> ~/.bash_profile`).
6. Run the installer with `$NETKIT_HOME/install` 
	* You can also specify the following options:
		* `--p4` to pre-download the P4 image
		* `--admin` to **remove** the wrapper (will require sudo before each Kathará command).
		* `--nopip` will skip the installation of the `ipaddress` library so that you can do it manually. 
7. You can optionally add NETKIT_HOME to your PATH, but the `NETKIT_HOME` variable is still required.
    * `export PATH=$PATH:$NETKIT_HOME` (you can also do this permanently by adding it to `~/.bash_profile`).
8. Remember to run Docker before using Kathará.

**Please note that Docker runs on MacOS inside virtual machine running Linux and managed by a proprietary hypervisor.**
