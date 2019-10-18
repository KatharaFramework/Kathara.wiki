Kathará depends on Docker. If you already have it installed you can probably skip to step 2. 

1. Install [Docker](https://www.docker.com/).
	* We suggest installing Docker from [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-convenience-script) with this simple instructions:
		* `curl -fsSL https://get.docker.com -o get-docker.sh`
		* `sudo sh get-docker.sh`
		* **The script require root or sudo privileges to run. Therefore, you should carefully examine and audit the scripts before running them.**
2. (suggested) Install **xterm** terminal emulator (usually `sudo apt install xterm`), that is used by default.
	* You can also specify a different terminal emulator by using `kathara settings` command.
3. Download the .deb file to a directory of your choice from a [Release](https://github.com/KatharaFramework/Kathara/releases).  
4. Install the .deb file using `sudo apt install ./<kathara_release_file_name>.deb`