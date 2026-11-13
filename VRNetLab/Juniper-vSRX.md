# Juniper vSRX

Example image: `vrnetlab/juniper_vsrx:23.2R1.13`. To build it, follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/juniper/vsrx/README.md).

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/juniper_vsrx:23.2R1.13"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[args]="--connection-mode tc --hostname r1 --username admin --password Admin@123"
```

## Device startup and CLI access

Create `r1.startup` so `kathara connect r1` waits for the VM and opens the
Junos CLI over SSH.

```sh
VM_ADDR=127.0.0.1
VM_USER=admin
VM_PASS='Admin@123'
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc
```

## Example of device configuration

Place this Junos configuration in `r1/config/startup-config.cfg`. The data
interfaces are `ge-0/0/0` and `ge-0/0/1`. The permissive security policies
and host-inbound settings are intended only for an isolated lab. vrnetlab
applies this file during startup; `r1.startup` is only for opening the CLI.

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
security {
    zones {
        security-zone trust {
            host-inbound-traffic {
                system-services { all; }
                protocols { all; }
            }
            interfaces { ge-0/0/0.0; }
        }
        security-zone untrust {
            host-inbound-traffic {
                system-services { all; }
                protocols { all; }
            }
            interfaces { ge-0/0/1.0; }
        }
    }
    policies {
        from-zone trust to-zone untrust {
            policy allow-all {
                match {
                    source-address any;
                    destination-address any;
                    application any;
                }
                then { permit; }
            }
        }
        from-zone untrust to-zone trust {
            policy allow-all {
                match {
                    source-address any;
                    destination-address any;
                    application any;
                }
                then { permit; }
            }
        }
    }
}
```
