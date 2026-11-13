# MikroTik RouterOS

Example image: `vrnetlab/mikrotik_routeros:7.21.5`. To build it, follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/mikrotik/routeros/README.md).

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/mikrotik_routeros:7.21.5"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[args]="--connection-mode tc --hostname r1"
```

## Device startup and CLI access

The RouterOS configuration is loaded by vrnetlab from
`r1/ftpboot/config.auto.rsc`; it does not need to be copied or imported by
`r1.startup`. The `r1.startup` below makes `kathara connect r1`
wait for the VM and open its RouterOS CLI over SSH instead of leaving you at
the container shell; it does not load the RouterOS configuration.

Create `r1.startup`:

```sh
VM_ADDR=172.31.255.30
VM_USER=vrnetlab
VM_PASS=VR-netlab9
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc
```

## Example of device configuration

Place this RouterOS script in `r1/ftpboot/config.auto.rsc`. The vrnetlab
launcher transfers this file to the guest over FTP during startup. The data
interfaces are `ether2` and `ether3`.

```routeros
/ip address add interface=ether2 address=10.0.1.254/24
/ip address add interface=ether3 address=10.0.2.254/24
```
