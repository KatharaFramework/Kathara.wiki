# Fortinet FortiGate (FortiOS)

Example image: `vrnetlab/vr-fortios:7.4.3`. To build it, follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/fortinet/fortigate/README.md).

Build the image from vrnetlab commit `0b0e3a1` or later: it fixes bootstrap
failures after the admin password change that this example triggers.
FortiOS 7.2.1 and later have no built-in evaluation license; provide a
license file as `r1/tftpboot/appliance.lic`, otherwise the VM may not forward
traffic.

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/vr-fortios:7.4.3"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[env]="CLAB_MGMT_PASSTHROUGH=false"
r1[args]="--connection-mode tc --hostname r1 --username admin --password admin"
```

## Device startup and CLI access

Create `r1.startup` so `kathara connect r1` waits for the VM and opens the
FortiOS CLI over SSH. The startup file runs in the container; it is separate
from the configuration file loaded by vrnetlab.

```sh
VM_ADDR=172.31.255.30
VM_USER=admin
VM_PASS='admin'
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc
```

## Example of device configuration

Place this configuration in `r1/config/startup-config.cfg`. The data
interfaces are `port2` and `port3`. vrnetlab applies this file after its
bootstrap; `r1.startup` is only for opening the CLI.

```text
config system interface
    edit "port2"
        set mode static
        set ip 10.0.1.254 255.255.255.0
        set allowaccess ping
    next
    edit "port3"
        set mode static
        set ip 10.0.2.254 255.255.255.0
        set allowaccess ping
    next
end
config firewall policy
    edit 1
        set name "allow-all"
        set srcintf "port2" "port3"
        set dstintf "port2" "port3"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
    next
end
```

The permissive firewall policy is intended only for an isolated lab.
