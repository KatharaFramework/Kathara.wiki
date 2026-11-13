# Nokia SR OS (vSIM)

Example image: `vrnetlab/nokia_sros:24.10.R1`, `sr-1` variant. To build it,
follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/nokia/sros/README.md).

SR OS requires a license: without it the container exits at startup. Either
place it next to the qcow2 image as `<image name>.license` when building the
vrnetlab image, or provide it at runtime as `r1/tftpboot/license.txt`.

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/nokia_sros:24.10.R1"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[args]="--connection-mode tc --hostname r1 --username admin --password admin --variant sr-1"
```

## Device startup and CLI access

Create `r1.startup` so `kathara connect r1` waits for the VM and opens the
SR OS CLI over SSH.

```sh
VM_ADDR=172.31.255.30
VM_USER=admin
VM_PASS='admin'
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc
```

## Example of device configuration

Place this configuration in `r1/tftpboot/config.txt`. The example uses
`1/1/c1/1` and `1/1/c2/1` as data interfaces; port names and breakout
settings depend on the selected variant. vrnetlab serves this as the TFTP
primary configuration during startup; `r1.startup` is only for opening the CLI.

```text
configure {
    card 1 {
        card-type iom-1
        mda 1 {
            mda-type me12-100gb-qsfp28
        }
    }
    system {
        name "r1"
    }
    port 1/1/c1 {
        admin-state enable
        connector {
            breakout c1-100g
        }
    }
    port 1/1/c1/1 {
        admin-state enable
    }
    port 1/1/c2 {
        admin-state enable
        connector {
            breakout c1-100g
        }
    }
    port 1/1/c2/1 {
        admin-state enable
    }
    router "Base" {
        interface "to-h1" {
            port 1/1/c1/1
            ipv4 {
                primary {
                    address 10.0.1.254
                    prefix-length 24
                }
            }
        }
        interface "to-h2" {
            port 1/1/c2/1
            ipv4 {
                primary {
                    address 10.0.2.254
                    prefix-length 24
                }
            }
        }
    }
}
```
