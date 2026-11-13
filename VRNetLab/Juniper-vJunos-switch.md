# Juniper vJunos-switch

Example image: `vrnetlab/juniper_vjunos-switch:23.2R1.14`. To build it,
follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/juniper/vjunosswitch/README.md).
This example configures the data interfaces as Layer 3 interfaces.

Build the image from vrnetlab commit `9af8a57` or later. With older versions
the container can hang before the VM starts (`docker logs` shows
`binary operator expected`), and `kathara connect r1` waits indefinitely.

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example. This image uses its
default guest credentials.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/juniper_vjunos-switch:23.2R1.14"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[args]="--connection-mode tc --hostname r1"
```

## Device startup and CLI access

Create `r1.startup` so `kathara connect r1` waits for the VM and opens the
Junos CLI over SSH. These default vJunos guest credentials are used by the
example.

```sh
VM_ADDR=127.0.0.1
VM_USER=admin
VM_PASS='admin@123'
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc
```

## Example of device configuration

Place this Junos configuration in `r1/config/startup-config.cfg`. The data
interfaces are `ge-0/0/0` and `ge-0/0/1`. vrnetlab applies this file during
startup; `r1.startup` is only for opening the CLI.

```text
interfaces {
    ge-0/0/0 {
        unit 0 {
            family inet {
                address 10.0.1.254/24;
            }
        }
    }
    ge-0/0/1 {
        unit 0 {
            family inet {
                address 10.0.2.254/24;
            }
        }
    }
}
```
