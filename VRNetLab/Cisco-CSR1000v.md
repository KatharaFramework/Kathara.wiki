# Cisco CSR1000v (IOS XE)

Example image: `vrnetlab/cisco_csr1000v:17.03.02`. To build it, follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/cisco/csr1000v/README.md).

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/cisco_csr1000v:17.03.02"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[args]="--connection-mode tc --hostname r1 --username vrnetlab --password VR-netlab9"
```

## Device startup and CLI access

Create `r1.startup` so `kathara connect r1` waits for the VM and opens the
IOS XE CLI over SSH. These SSH options support the algorithms used by this
image.

```sh
VM_ADDR=127.0.0.1
VM_USER=vrnetlab
VM_PASS='VR-netlab9'
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR -o KexAlgorithms=+diffie-hellman-group14-sha1 -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc
```

## Example of device configuration

Place this configuration in `r1/config/startup-config.cfg`. The data
interfaces are `GigabitEthernet2` and `GigabitEthernet3`. vrnetlab applies
this file during startup; `r1.startup` is only for opening the CLI.

```text
interface GigabitEthernet2
 ip address 10.0.1.254 255.255.255.0
 no shutdown
!
interface GigabitEthernet3
 ip address 10.0.2.254 255.255.255.0
 no shutdown
!
```
