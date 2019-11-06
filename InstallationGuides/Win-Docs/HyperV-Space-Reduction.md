This guide is **ONLY** for Windows users who wants to reduce the space used by the Docker Hyper-V Virtual Machine

## Step 1: Prerequisites

The following prerequisites are required to successfully run Client Hyper-V on Windows 10:

- [Hyper-V installation on Windows 10](https://github.com/KatharaFramework/Kathara/blob/master/doc/HyperV.pdf)
- Docker is installed and has been used but is **NOT** running during this procedure.

## Step 2: Access Hyper-V Manager console

1. Access Hyper-V Manager as Administrator from "Administrative Tools" menu selection on the Start Menu

![Hyper-V Manager](InstallationGuides/Win-Docs/Images/hypervmanager.png)

2. Click on "Edit Disk" in the right menu

![Edit Disk](InstallationGuides/Win-Docs/Images/edit-disk.png)

3. Go forward and select the Moby Linux disk that usually corresponds to Docker

![Moby Disk 1](InstallationGuides/Win-Docs/Images/moby-disk.png)

![Moby Disk 2](InstallationGuides/Win-Docs/Images/moby-disk-1.png)

4. Select "Compact" and end the procedure

![Compact](InstallationGuides/Win-Docs/Images/compact.png)

5. Wait for the procedure to end and enjoy your free disk space.