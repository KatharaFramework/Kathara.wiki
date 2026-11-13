# Cisco Nexus 9000v (NX-OS)

Example image: `vrnetlab/cisco_n9kv:10.4.3`. To build it, follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/cisco/n9kv/README.md).

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/cisco_n9kv:10.4.3"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[args]="--connection-mode tc --hostname r1 --username vrnetlab --password VR-netlab9"
```

## Device startup and CLI access

Create `r1.startup` so `kathara connect r1` waits for the VM and opens the
NX-OS CLI over SSH. The startup file runs in the container; it is separate
from the configuration file loaded by vrnetlab.

```sh
VM_ADDR=127.0.0.1
VM_USER=vrnetlab
VM_PASS='VR-netlab9'
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc
```

## Example of device configuration

Place this configuration in `r1/config/startup-config.cfg`. The data
interfaces are `Ethernet1/1` and `Ethernet1/2`. vrnetlab applies this file
during startup; `r1.startup` is only for opening the CLI.

```text
interface Ethernet1/1
 no switchport
 ip address 10.0.1.254/24
 no shutdown
interface Ethernet1/2
 no switchport
 ip address 10.0.2.254/24
 no shutdown
```
