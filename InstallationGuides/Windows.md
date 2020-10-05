Kathará depends on Docker. If you already have it installed you can skip to step 2. 

**This guide applies only on Windows 10 _Pro_, if you have a _Home_ version you can either install a virtual machine with Linux or buy a _Pro_ license for your PC.**

1. Install [Docker](https://www.docker.com/) from [here](https://www.docker.com/community-edition#/download).
	* **During the installation procedure DO NOT flag "Use Windows Containers"**, Kathará works only with default (Linux) containers.
	* **NB**: If you choose to install Docker using WLS2, after installing Kathará (completing this guide), you need to run `kathara settings` and set `Enable WLS2 Support` to `True`.
	* **NB**: If you choose to install Docker using Hyper-V (and NOT WLS2), this will also download and enable Hyper-V. If you later want to use another hypervisor like VMware or Virtual Box, then you will have to disable Hyper-V and restart your PC. If you later need to use Docker or Kathará again, you'll have to re-enable Hyper-V and restart. **This will require that Virtualization technology is enabled in your system BIOS**. For more information and an example check out [this link](HyperV-Installation-on-Windows-10).
2. Download the setup file to a directory of your choice from a [Release](https://github.com/KatharaFramework/Kathara/releases).  
3. You may also need to share the drive that will contain the labs and the drive with your user folder (it can be done from Docker settings, from the tray icon), as shown [here](InstallationGuides/InstallationImages/winshare.png) (note that you may have/need different drives).
4. Run the setup wizard and follow the instructions.
5. If you setup Docker using WLS2, execute `kathara settings` and set `Enable WLS2 Support` to `True`.
6. Remember to run Docker before using Kathará.

**Please note that Docker runs on Windows inside a virtual machine running Linux and managed by Hyper-V. The virtual hard drive usually takes a variable amount of space depending on the number of Docker images that you compile and can go up to about 60 GBytes. However the space occupation can be drastically reduced by removing unused Docker images with the command `docker system prune` and by following [this procedure](HyperV-Space-Reduction). This can be used every time your virtual disk space goes up because of some Docker Images you later decide to remove**

## Use Kathará on 4GB RAM Systems

If your system has 4GB of RAM, you should reduce the amount of memory used by Docker virtual machine. 

To do so, right click on the Docker icon on the tray bar and click `Settings`:

![Docker Tray Icon](InstallationGuides/InstallationImages/docker-tray-bar.png)

On the Settings window go to `Advanced`:

![Docker Advanced Settings](InstallationGuides/InstallationImages/advanced-window.png)

Drag the `Memory` slider to `1024 MB` and click `Apply`:

![Docker 1G RAM](InstallationGuides/InstallationImages/1gb-ram.png)

Docker virtual machine will restart with the new settings, this will take a while.