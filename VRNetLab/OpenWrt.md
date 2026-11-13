# OpenWrt

Example image: `vrnetlab/openwrt_openwrt:23.05.2`. To build it, follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/openwrt/README.md).

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/openwrt_openwrt:23.05.2"
r1[entrypoint]="/bin/sh"
r1[args]="/shared/r1-entrypoint.sh"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[env]="CONNECTION_MODE=tc"
r1[env]="USERNAME=root"
r1[env]="PASSWORD=VR-netlab9"
```

## Device startup

Kathara starts the container without an address on `eth0`, while the
OpenWrt launcher expects an address and a route. Create
`shared/r1-entrypoint.sh` to prepare management networking before starting
vrnetlab. The lab's `shared` folder is mounted in the container as `/shared`
when Kathara's `shared_mount` setting is enabled (the default):

```sh
#!/bin/sh
i=0
while [ ! -e /sys/class/net/eth0 ] && [ "$i" -lt 30 ]; do
    sleep 1
    i=$((i + 1))
done
ip -4 addr show dev eth0 | grep -q inet || ip addr add 169.254.100.2/24 dev eth0
i=0
while ! ip -4 route show default | grep -q . && [ "$i" -lt 10 ]; do
    sleep 1
    i=$((i + 1))
done
ip -4 route show default | grep -q . || ip route add default via 169.254.100.1 dev eth0 onlink
exec uv run /launch.py "$@"
```

Create `r1.startup` to make `kathara connect r1` open the OpenWrt shell over
SSH and run `r1/etc/r1.sh` inside the guest after it is ready. This file runs
in the Kathara container; vrnetlab itself starts the VM:

```sh
VM_ADDR=127.0.0.1
VM_USER=root
VM_PASS=VR-netlab9
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"

echo "until grep -qs ^0 /health; do sleep 5; done; until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR" >> /root/.bashrc

setsid nohup bash -c "
until grep -qs ^0 /health; do sleep 5; done
until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done
until sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR 'sh -s' < /etc/r1.sh; do sleep 5; done
" > /var/log/os-config.log 2>&1 < /dev/null &
```

## Example of device configuration

Place this UCI configuration in `r1/etc/r1.sh`. The data interfaces are
`eth1` and `eth2`.

```sh
uci -q delete network.lan
uci -q delete network.wan
uci -q delete network.wan6
uci set network.a=interface
uci set network.a.device='eth1'
uci set network.a.proto='static'
uci set network.a.ipaddr='10.0.1.254'
uci set network.a.netmask='255.255.255.0'
uci set network.b=interface
uci set network.b.device='eth2'
uci set network.b.proto='static'
uci set network.b.ipaddr='10.0.2.254'
uci set network.b.netmask='255.255.255.0'
uci commit network
/etc/init.d/firewall stop
/etc/init.d/network restart
```
