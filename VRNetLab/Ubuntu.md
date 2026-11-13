# Ubuntu as a router

Example image: `vrnetlab/canonical_ubuntu:jammy`. To build it, follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/ubuntu/README.md).

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/canonical_ubuntu:jammy"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[args]="--connection-mode tc --hostname r1 --username sysadmin --password sysadmin"
```

## Device startup

Create `r1.startup` to make `kathara connect r1` open the Ubuntu shell over
SSH and run `r1/etc/r1.sh` inside the guest after it is ready. This file runs
in the Kathara container; vrnetlab itself starts the VM:

```sh
VM_ADDR=127.0.0.1
VM_USER=sysadmin
VM_PASS=sysadmin
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc

setsid nohup bash -c "
until grep -qs ^0 /health; do sleep 5; done
until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done
until sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR 'sh -s' < /etc/r1.sh; do sleep 5; done
" > /var/log/os-config.log 2>&1 < /dev/null &
```

## Example of device configuration

Place this configuration script in `r1/etc/r1.sh`. The data interfaces are
`ens2` and `ens3`.

```sh
sudo ip addr add 10.0.1.254/24 dev ens2
sudo ip link set ens2 up
sudo ip addr add 10.0.2.254/24 dev ens3
sudo ip link set ens3 up
sudo sysctl -w net.ipv4.ip_forward=1
```
