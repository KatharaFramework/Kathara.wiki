# Virtual appliances with vrnetlab

Kathará allows running various vendor images through
[vrnetlab](https://github.com/srl-labs/vrnetlab).

vrnetlab packages a network operating system as a QEMU virtual machine inside
a Docker container. Kathará connects the container to the lab collision
domains and vrnetlab maps the container interfaces to the VM interfaces, so
the appliance takes part in the lab like any other device.

The guides in this section are written for the
[srl-labs/vrnetlab](https://github.com/srl-labs/vrnetlab) fork: they rely on
its `tc` connection mode, which the original `vrnetlab/vrnetlab` project does
not provide.

## Requirements

- **Images.** vrnetlab does not distribute appliance images. Build each image
  locally from the vendor's disk image, following the README in the
  appliance's folder of the vrnetlab repository. Licenses vary by vendor and
  version; obtain and use vendor software in accordance with the vendor's
  terms.
- **KVM.** The VMs need hardware acceleration, so `/dev/kvm` must be available
  on the host. If the host is itself a virtual machine, enable nested
  virtualization.
- **Root privileges.** The appliances run as privileged containers
  (`privileged` option in `lab.conf`), which requires running Kathará as root.

## Supported appliances

We do not have access to every appliance image, so not every guide has been
tested. If you find a problem in a guide, or you successfully run an example
marked **No** in the table, please
[open an issue](https://github.com/KatharaFramework/Kathara/issues).

| Appliance | Default VM resources | Tested |
|---|---:|:---:|
| [Arista vEOS](Arista-vEOS) | 2 GB RAM, 2 vCPUs | No |
| [Cisco CSR1000v](Cisco-CSR1000v) | 4 GB RAM, 1 vCPU | No |
| [Cisco Nexus 9000v](Cisco-Nexus-9000v) | 10 GB RAM, 4 vCPUs | No |
| [Cisco IOS-XRv 9000](Cisco-IOS-XRv-9000) | 24 GB RAM, 4 vCPUs | No |
| [Fortinet FortiGate](FortiGate) | 2 GB RAM, 1 vCPU | No |
| [Juniper vJunos-router](Juniper-vJunos-router) | 5 GB RAM, 4 vCPUs | No |
| [Juniper vJunos-switch](Juniper-vJunos-switch) | 5 GB RAM, 4 vCPUs | No |
| [Juniper vSRX](Juniper-vSRX) | 4 GB RAM, 2 vCPUs | No |
| [MikroTik RouterOS](MikroTik-RouterOS) | 256 MB RAM, 1 vCPU | Yes |
| [Nokia SR OS (vSIM)](Nokia-SR-OS) | 5 GB RAM, 2 vCPUs (`sr-1` variant) | No |
| [OpenWrt](OpenWrt) | 128 MB RAM, 1 vCPU | Yes |
| [Palo Alto PAN-OS](Palo-Alto-PAN-OS) | 6 GB RAM, 2 vCPUs | No |
| [SONiC-VS](SONiC-VS) | 4 GB RAM, 2 vCPUs | Yes |
| [Ubuntu](Ubuntu) | 512 MB RAM, 1 vCPU | Yes |

The figures are the RAM and vCPUs that vrnetlab assigns to the VM by default.
The host must have them available for every appliance in the lab.

## Structure of the guides

Each guide configures a single device named `r1` and provides:

- the device-specific `lab.conf` settings;
- the `r1.startup` file;
- an example device configuration and where to place it in the lab directory.

`r1.startup` runs in the Kathará container, not in the VM. Since the container
shell is not the appliance CLI, the script makes `kathara connect r1` wait
until the VM is ready and then open the appliance CLI over SSH.

For most appliances this is all `r1.startup` does, because vrnetlab itself
loads the vendor configuration file at boot. For some images (e.g., OpenWrt, SONiC-VS, and
Ubuntu) the script also applies the example configuration to the VM over SSH. The specific guides indicate to which images this applies.