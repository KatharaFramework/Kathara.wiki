# Differences between Kathara and Megalos

Starting from version 3.0.0, Kathará officially supports Kubernetes as a backend virtualization system. Unfortunately, due to some design decisions and compatibility issues there are a few differences when deploying a network scenario over Kubernetes.

- To deploy the CNI used by Kathará to work over Kubernetes, you need to have permission to schedule Pods on the master node. Unfortunately, on public cloud automatic deployments you don't have this permission. 
- The network interfaces defined for a specific device are called "netX", instead of "ethX". Inside each device, there is also a "eth0" interface used by Kubernetes to check the status of that device. ANY change made over the "eth0" interface will trigger a deletion of that device and a re-schedule.
- The "hosthome" directory is not mounted. 
- The "shared" directory is mounted over "/home/shared" of the worker node where that device is running. So the directory content will be different if another device is scheduled over another worker node.
- Inside a network scenario, the .tar.gz of each device directory must not exceed 3MB. Notice that the .tar.gz is automatically executed by Kathará and will raise a dedicated exception if it is bigger than 3MB.
- When a network scenario is deployed, terminals are never open. To access a device shell there is the `kathara connect` command.
- When a network scenario is started, Kathará only deploys the network scenario to the Kubernetes API server, but does not wait until it is fully scheduled. You can check the progress through the `kathara linfo` command.
- The collision domain name cannot be over 4 characters length. This is needed to assign VXLAN ids (further details in next chapter).
- The script defined in the `.startup` file must exit itself. E.g. you cannot put a line to something hanging.
- When a routing daemon is used, the "eth0" network interface MUST be disabled inside the routing daemon. Moreover, the Kubernetes subnet must be denied. Here you can find an example on how to acheive this on the Quagga routing daemon:
```
	router ospf/rip
        passive-interface eth0
        !
        ! AFTER NETWORK AND REDISTRIBUTE SECTIONS
        !
        distribute-list noeth0 out kernel
        !
        access-list noeth0 deny  XX.YY.ZZ.KK/AA = Kubernetes Subnet (es. 172.0.0.0/8)
        access-list noeth0 permit any
        !
```

# Using Kathará with Kubernetes

- Install the [Megalos-CNI](https://github.com/KatharaFramework/Megalos-CNI) on your Kubernetes cluster.
- If Kathará is not installed in the master node, use `kathara settings` to set-up a remote connection with the Kubernetes API server (URL and api-key are required).
- Start playing with your network scenarios.