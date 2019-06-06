This feature allows the Kathara framework to outsource collision domains to external networks by send network traffic created with kathara by the host's physical interfaces.

It's possible to separate traffic of different collision domains using VLANs. In particular, many subinterfaces are created as many as the VLANs used to separate the various domains starting from the pre-existing physical network interfaces.

This feature is only available on Linux platform and need root permission to be used.

Syntax example:

It's necessary to write a configuration file named external.conf, it's structured as follows:
On each line it is necessary to indicate two parameters: collision domain and physical network interface on which traffic is to be send.

Optionally, the second parameter can have a syntax like: <interface_name>. # ID_VLAN
In this way, the traffic of the specified collision domain will be tagged with the specified vlan id.
I's also possible use the same physical network interface to generate different subinterfaces each with a different vlan_id.

vlan_id 0 and 4095 are reserved and can not be used.

**Keep attention to what you are doing, these operations if performed incorrectly could damage your network.**

## Example external.conf file:

```
# collision domain A NIC enp9s0
A enp9s0
# collision domain A NIC enp9s0 ID_vlan = 20
B enp9s0.20
# collision domain C NIC eth1 ID_vlan = 4001
C eth1.4001
```
