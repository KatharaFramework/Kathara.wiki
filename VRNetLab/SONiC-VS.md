# SONiC-VS

Example image: `vrnetlab/sonic_sonic-vs:202505`. To build it, follow the
[vrnetlab instructions](https://github.com/srl-labs/vrnetlab/blob/master/sonic/README.md).

## Kathara device settings

Add these device-specific lines to `lab.conf`. `mgmt`, `A`, and `B` are the
management and data networks used by this example.

```i
r1[0]="mgmt"
r1[1]="A"
r1[2]="B"
r1[image]="vrnetlab/sonic_sonic-vs:202505"
r1[privileged]="true"
r1[env]="CLAB_INTFS=2"
r1[args]="--connection-mode tc --hostname r1 --username admin --password admin"
r1[shell]="/bin/bash"
```

## Device startup

Create `r1.startup` to run `r1/etc/r1.sh` inside the guest after it is ready
and make the terminal automatically opened for `r1` by `kathara lstart` (or
`kathara connect r1`) open `sonic-cli` directly over SSH. The CLI connection
waits until the initial config has finished, because changing the data
interfaces can briefly interrupt SSH management, and until the REST server of
the `mgmt-framework` container answers, because `sonic-cli` needs it and exits
at once (closing the terminal) if it starts too early. Kathara waits for
`r1.startup` to finish before launching its terminal; the script starts the
config loader in the background. This file runs in the Kathara container;
vrnetlab starts the VM:

```sh
VM_ADDR=127.0.0.1
VM_USER=admin
VM_PASS=admin
SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR -o ConnectTimeout=5 -o ServerAliveInterval=5 -o ServerAliveCountMax=2"

rm -f /run/sonic-config.done
echo "until grep -qs ^0 /health; do sleep 5; done; until test -e /run/sonic-config.done; do sleep 5; done; until sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR curl -sko /dev/null https://127.0.0.1/ >/dev/null 2>&1; do sleep 5; done; exec sshpass -p '$VM_PASS' ssh -tt $SSH_OPTS $VM_USER@$VM_ADDR sonic-cli" >> /root/.bashrc

setsid nohup bash -c "
until grep -qs ^0 /health; do sleep 5; done
until ssh-keyscan -T 5 $VM_ADDR 2>/dev/null | grep -q .; do sleep 5; done
if sshpass -p '$VM_PASS' ssh $SSH_OPTS $VM_USER@$VM_ADDR 'sh -s' < /etc/r1.sh; then
    echo config applied
else
    echo 'SSH ended while applying config; verify interfaces from the serial console'
fi
touch /run/sonic-config.done
" > /var/log/os-config.log 2>&1 < /dev/null &
```

This Kathara example applies targeted CLI commands over SSH. The upstream
vrnetlab launcher also accepts a complete SONiC database configuration at
`/config/config_db.json` (provided by Kathara as `r1/config/config_db.json`);
that file replaces the default configuration.

## Example of device configuration

Place this configuration script in `r1/etc/r1.sh`. The data interfaces are
`Ethernet0` and `Ethernet4`. Remove the default addresses from these ports
before assigning the lab addresses.

```sh
for k in $(sudo sonic-db-cli CONFIG_DB keys 'INTERFACE|Ethernet*|10.0.0.*'); do
    sudo sonic-db-cli CONFIG_DB del "$k" > /dev/null
done
sudo config interface ip add Ethernet0 10.0.1.254/24
sudo config interface startup Ethernet0
sudo config interface ip add Ethernet4 10.0.2.254/24
sudo config interface startup Ethernet4
```
