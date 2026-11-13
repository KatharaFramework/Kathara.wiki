# Palo Alto PAN-OS

Example image: `vrnetlab/paloalto_pa-vm:10.1.6`. To build it, follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/paloalto/pan/README.md).

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/paloalto_pa-vm:10.1.6"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[args]="--connection-mode tc --hostname r1 --username admin --password Admin@123"
```

## Device startup and CLI access

Create `r1.startup` so `kathara connect r1` waits for the VM and opens the
PAN-OS CLI over SSH.

```sh
VM_ADDR=127.0.0.1
VM_USER=admin
VM_PASS='Admin@123'
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc
```

## Example of device configuration

Place these PAN-OS configuration commands in
`r1/config/startup-config.cfg`. The data interfaces are `ethernet1/1` and
`ethernet1/2`. vrnetlab applies this file during startup; `r1.startup` is only
for opening the CLI.

```text
set network interface ethernet ethernet1/1 layer3 ip 10.0.1.254/24
set network interface ethernet ethernet1/2 layer3 ip 10.0.2.254/24
set network virtual-router default interface [ ethernet1/1 ethernet1/2 ]
set zone trust network layer3 ethernet1/1
set zone untrust network layer3 ethernet1/2
set rulebase security rules allow-all from any to any source any destination any application any service any action allow
set network profiles interface-management-profile allow-ping ping yes
set network interface ethernet ethernet1/1 layer3 interface-management-profile allow-ping
set network interface ethernet ethernet1/2 layer3 interface-management-profile allow-ping
```

The permissive security rule is intended only for an isolated lab.
