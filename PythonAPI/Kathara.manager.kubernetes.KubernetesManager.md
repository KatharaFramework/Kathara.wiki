<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesManager`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L27"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesManager`
Class responsible for interacting with Kubernetes API. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L32"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L930"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.check_image`

```python
check_image(image_name: str) → None
```

Useless. The Check of the image is delegated to Kubernetes. 



**Args:**
 
 - <b>`image_name`</b> (str):  The name of the image 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L147"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.connect_machine_to_link`

```python
connect_machine_to_link(
    machine: Kathara.model.Machine.Machine,
    link: Kathara.model.Link.Link,
    mac_address: Optional[str] = None
) → None
```

Connect a Kathara device to a collision domain. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A Kathara machine object. 
 - <b>`link`</b> (Kathara.model.Link):  A Kathara collision domain object. 
 - <b>`mac_address`</b> (Optional[str]):  The MAC address to assign to the interface. 



**Returns:**
 None 



**Raises:**
 
 - <b>`NotSupportedError`</b>:  Unable to update a running device on Kubernetes. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L371"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.connect_tty`

```python
connect_tty(
    machine_name: str,
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    shell: str = None,
    logs: bool = False,
    wait: Union[bool, Tuple[int, float]] = True
) → None
```

Connect to a device in a running network scenario, using the specified shell. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`shell`</b> (str):  The name of the shell to use for connecting. 
 - <b>`logs`</b> (bool):  If True, print startup logs on stdout. 
 - <b>`wait`</b> (Union[bool, Tuple[int, float]]):  If True, wait indefinitely until the end of the startup commands  execution before connecting. If a tuple is provided, the first value indicates the number of retries  before stopping waiting and the second value indicates the time interval to wait for each retry.  Default is True. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L411"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.connect_tty_obj`

```python
connect_tty_obj(
    machine: Kathara.model.Machine.Machine,
    shell: str = None,
    logs: bool = False,
    wait: Union[bool, Tuple[int, float]] = True
) → None
```

Connect to a device in a running network scenario, using the specified shell. 



**Args:**
 
 - <b>`machine`</b> (Machine):  The device to connect. 
 - <b>`shell`</b> (str):  The name of the shell to use for connecting. 
 - <b>`logs`</b> (bool):  If True, print startup logs on stdout. 
 - <b>`wait`</b> (Union[bool, Tuple[int, float]]):  If True, wait indefinitely until the end of the startup commands  execution before connecting. If a tuple is provided, the first value indicates the number of retries  before stopping waiting and the second value indicates the time interval to wait for each retry.  Default is True. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified device is not associated to any network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L509"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.copy_files`

```python
copy_files(
    machine: Kathara.model.Machine.Machine,
    guest_to_host: Dict[str, Union[str, io.IOBase]]
) → None
```

Copy files on a running device in the specified paths. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A running device object. It must have the api_object field populated. 
 - <b>`guest_to_host`</b> (Dict[str, Union[str, io.IOBase]]):  A dict containing the device path as key and a  fileobj to copy in path as value or a path to a file. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L85"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.deploy_lab`

```python
deploy_lab(
    lab: Kathara.model.Lab.Lab,
    selected_machines: Optional[Set[str]] = None,
    excluded_machines: Optional[Set[str]] = None
) → None
```

Deploy a Kathara network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  A Kathara network scenario. 
 - <b>`selected_machines`</b> (Optional[Set[str]]):  If not None, deploy only the specified devices. 
 - <b>`excluded_machines`</b> (Optional[Set[str]]):  If not None, exclude devices from being deployed. 



**Returns:**
 None 



**Raises:**
 
 - <b>`NonSequentialMachineInterfaceError`</b>:  If there is a missing interface number in any device of the lab. 
 - <b>`MachineNotFoundError`</b>:  If the specified devices are not in the network scenario specified. 
 - <b>`LabAlreadyExistsError`</b>:  If a network scenario is deployed while it is terminating its execution. 
 - <b>`ApiError`</b>:  If the Kubernetes APIs throw an exception. 
 - <b>`InvocationError`</b>:  If both `selected_machines` and `excluded_machines` are specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L65"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.deploy_link`

```python
deploy_link(link: Kathara.model.Link.Link) → None
```

Deploy a Kathara collision domain. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link):  A Kathara collision domain object. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the collision domain specified is not associated to any network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L40"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.deploy_machine`

```python
deploy_machine(machine: Kathara.model.Machine.Machine) → None
```

Deploy a Kathara device. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A Kathara machine object. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified device is not associated to any network scenario. 
 - <b>`NonSequentialMachineInterfaceError`</b>:  If there is a missing interface number in any device of the lab. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L163"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.disconnect_machine_from_link`

```python
disconnect_machine_from_link(
    machine: Kathara.model.Machine.Machine,
    link: Kathara.model.Link.Link,
    keep_link: bool = False
) → None
```

Disconnect a Kathara device from a collision domain. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A Kathara machine object. 
 - <b>`link`</b> (Kathara.model.Link):  The Kathara collision domain from which disconnect the device. 
 - <b>`keep_link`</b> (bool):  Keep collision domain. Default: False. 



**Returns:**
 None 



**Raises:**
 
 - <b>`NotSupportedError`</b>:  Unable to update a running device on Kubernetes. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L435"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.exec`

```python
exec(
    machine_name: str,
    command: Union[List[str], str],
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    wait: Union[bool, Tuple[int, float]] = False,
    stream: bool = True
) → Union[Kathara.manager.kubernetes.exec_stream.KubernetesExecStream.KubernetesExecStream, Tuple[bytes, bytes, int]]
```

Exec a command on a device in a running network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`command`</b> (Union[List[str], str]):  The command to exec on the device. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`wait`</b> (Union[bool, Tuple[int, float]]):  If True, wait indefinitely until the end of the startup commands  execution before executing the command. If a tuple is provided, the first value indicates the  number of retries before stopping waiting and the second value indicates the time interval to wait  for each retry. Default is False. 
 - <b>`stream`</b> (bool):  If True, return a KubernetesExecStream object. If False,  returns a tuple containing the complete stdout, the stderr, and the return code of the command. 



**Returns:**
 
 - <b>`Union[KubernetesExecStream, Tuple[bytes, bytes, int]]`</b>:  A KubernetesExecStream object or a tuple containing the stdout, the stderr and the return code of the command. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 
 - <b>`MachineBinaryError`</b>:  If the binary of the command is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L478"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.exec_obj`

```python
exec_obj(
    machine: Kathara.model.Machine.Machine,
    command: Union[List[str], str],
    wait: Union[bool, Tuple[int, float]] = False,
    stream: bool = True
) → Union[Kathara.manager.kubernetes.exec_stream.KubernetesExecStream.KubernetesExecStream, Tuple[bytes, bytes, int]]
```

Exec a command on a device in a running network scenario. 



**Args:**
 
 - <b>`machine`</b> (Machine):  The device to connect. 
 - <b>`command`</b> (Union[List[str], str]):  The command to exec on the device. 
 - <b>`wait`</b> (Union[bool, Tuple[int, float]]):  If True, wait indefinitely until the end of the startup commands  execution before executing the command. If a tuple is provided, the first value indicates the  number of retries before stopping waiting and the second value indicates the time interval to wait  for each retry. Default is False. 
 - <b>`stream`</b> (bool):  If True, return a KubernetesExecStream object. If False,  returns a tuple containing the complete stdout, the stderr, and the return code of the command. 



**Returns:**
 
 - <b>`Union[KubernetesExecStream, Tuple[bytes, bytes, int]]`</b>:  A KubernetesExecStream object or a tuple containing the stdout, the stderr and the return code of the command. 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified device is not associated to any network scenario. 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 
 - <b>`MachineBinaryError`</b>:  If the binary of the command is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L950"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_formatted_manager_name`

```python
get_formatted_manager_name() → str
```

Return a formatted string containing the current manager name. 



**Returns:**
 
 - <b>`str`</b>:  A formatted string containing the current manager name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L671"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_lab_from_api`

```python
get_lab_from_api(lab_hash: str = None, lab_name: str = None) → Lab
```

Return the network scenario (specified by the hash or name), building it from API objects. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_name. 



**Returns:**
 
 - <b>`Lab`</b>:  The built network scenario. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L604"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_link_api_object`

```python
get_link_api_object(
    link_name: str,
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    all_users: bool = False
) → Any
```

Return the corresponding API object of a collision domain in a network scenario. 



**Args:**
 
 - <b>`link_name`</b> (str):  The name of the collision domain. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`all_users`</b> (bool):  If True, return information about collision domains of all users. 



**Returns:**
 
 - <b>`Any`</b>:  Kubernetes API object of the network. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 
 - <b>`LinkNotFoundError`</b>:  If the collision domain is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L872"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_link_stats`

```python
get_link_stats(
    link_name: str,
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    all_users: bool = False
) → Generator[Optional[Kathara.manager.kubernetes.stats.KubernetesLinkStats.KubernetesLinkStats], NoneType, NoneType]
```

Return information of the specified deployed network in a specified network scenario. 



**Args:**
 
 - <b>`link_name`</b> (str):  The name of the collision domain for which statistics are requested. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`all_users`</b> (bool):  If True, return information about the networks of all users. 



**Returns:**
 
 - <b>`Generator[Optional[KubernetesLinkStats], None, None]`</b>:  A generator containing the KubernetesLinkStats object with the network info. Returns None if the network is not found. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L910"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_link_stats_obj`

```python
get_link_stats_obj(
    link: Kathara.model.Link.Link,
    all_users: bool = False
) → Generator[Optional[Kathara.manager.kubernetes.stats.KubernetesLinkStats.KubernetesLinkStats], NoneType, NoneType]
```

Return information of the specified deployed network in a specified network scenario. 



**Args:**
 
 - <b>`link`</b> (Link):  The collision domain for which statistics are requested. 
 - <b>`all_users`</b> (bool):  If True, return information about the networks of all users. 



**Returns:**
 
 - <b>`Generator[Optional[ILinkStats], None, None]`</b>:  A generator containing the ILinkStats object with the network info. Returns None if the network is not found. 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified device is not associated to any network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L642"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_links_api_objects`

```python
get_links_api_objects(
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    all_users: bool = False
) → List[Any]
```

Return API objects of collision domains in a network scenario. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. 
 - <b>`all_users`</b> (bool):  If True, return information about collision domains of all users. 



**Returns:**
 
 - <b>`List[Any]`</b>:  Kubernetes API objects of networks. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L840"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_links_stats`

```python
get_links_stats(
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    link_name: str = None,
    all_users: bool = False
) → Generator[Dict[str, Kathara.manager.kubernetes.stats.KubernetesLinkStats.KubernetesLinkStats], NoneType, NoneType]
```

Return information about deployed networks. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. 
 - <b>`link_name`</b> (str):  If specified return all the networks with link_name. 
 - <b>`all_users`</b> (bool):  If True, return information about the networks of all users. 



**Returns:**
 
 - <b>`Generator[Dict[str, KubernetesLinkStats], None, None]`</b>:  A generator containing dicts that has API Object  identifier as keys and KubernetesLinkStats objects as values. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L537"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_machine_api_object`

```python
get_machine_api_object(
    machine_name: str,
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    all_users: bool = False
) → V1Pod
```

Return the corresponding API object of a running device in a network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`all_users`</b> (bool):  If True, return information about devices of all users. 



**Returns:**
 
 - <b>`client.V1Pod`</b>:  A Kubernetes Pod. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 
 - <b>`MachineNotFoundError`</b>:  If the device is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L781"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_machine_stats`

```python
get_machine_stats(
    machine_name: str,
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    all_users: bool = False
) → Generator[Optional[Kathara.manager.kubernetes.stats.KubernetesMachineStats.KubernetesMachineStats], NoneType, NoneType]
```

Return information of the specified device in a specified network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device for which statistics are requested. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`all_users`</b> (bool):  If True, search the device among all the users devices. 



**Returns:**
 
 - <b>`Generator[Optional[KubernetesMachineStats], None, None]`</b>:  A generator containing the KubernetesMachineStats object with the device info. Returns None if the device is not found. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L819"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_machine_stats_obj`

```python
get_machine_stats_obj(
    machine: Kathara.model.Machine.Machine,
    all_users: bool = False
) → Generator[Optional[Kathara.manager.kubernetes.stats.KubernetesMachineStats.KubernetesMachineStats], NoneType, NoneType]
```

Return information of the specified device in a specified network scenario. 



**Args:**
 
 - <b>`machine`</b> (Machine):  The device for which statistics are requested. 
 - <b>`all_users`</b> (bool):  If True, search the device among all the users devices. 



**Returns:**
 
 - <b>`Generator[Optional[IMachineStats], None, None]`</b>:  A generator containing the IMachineStats object with the device info. Returns None if the device is not found. 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified device is not associated to any network scenario. 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L575"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_machines_api_objects`

```python
get_machines_api_objects(
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    all_users: bool = False
) → List[kubernetes.client.models.v1_pod.V1Pod]
```

Return API objects of running devices. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. 
 - <b>`all_users`</b> (bool):  If True, return information about devices of all users. 



**Returns:**
 
 - <b>`List[client.V1Pod]`</b>:  Kubernetes Pod objects of devices. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L749"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_machines_stats`

```python
get_machines_stats(
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    machine_name: str = None,
    all_users: bool = False
) → Generator[Dict[str, Kathara.manager.kubernetes.stats.KubernetesMachineStats.KubernetesMachineStats], NoneType, NoneType]
```

Return information about the running devices. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. 
 - <b>`machine_name`</b> (str):  If specified return all the devices with machine_name. 
 - <b>`all_users`</b> (bool):  If True, return information about the device of all users. 



**Returns:**
 
 - <b>`Generator[Dict[str, KubernetesMachineStats], None, None]`</b>:  A generator containing dicts that has API Object  identifier as keys and KubernetesMachineStats objects as values. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L942"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_release_version`

```python
get_release_version() → str
```

Return the current manager version. 



**Returns:**
 
 - <b>`str`</b>:  The current manager version. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L524"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.retrieve_files`

```python
retrieve_files(
    machine: Kathara.model.Machine.Machine,
    src: str,
    dst: str
) → None
```

Copy files from a running device path to the host. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A running device object. It must have the api_object field populated. 
 - <b>`src`</b> (str):  The path of the file or folder to copy from the device. 
 - <b>`dst`</b> (str):  The destination path on the host. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L257"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.undeploy_lab`

```python
undeploy_lab(
    lab_hash: Optional[str] = None,
    lab_name: Optional[str] = None,
    lab: Optional[Kathara.model.Lab.Lab] = None,
    selected_machines: Optional[Set[str]] = None,
    excluded_machines: Optional[Set[str]] = None,
    selected_links: Optional[Set[str]] = None
) → None
```

Undeploy a Kathara network scenario. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`selected_machines`</b> (Optional[Set[str]]):  If not None, undeploy only the specified devices. 
 - <b>`excluded_machines`</b> (Optional[Set[str]]):  If not None, exclude devices from being undeployed. 
 - <b>`selected_links`</b> (Optional[Set[str]]):  If not None, undeploy only the specified collision domains. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified,  or if both `selected_machines` and `excluded_machines` are specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L224"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.undeploy_link`

```python
undeploy_link(link: Kathara.model.Link.Link) → None
```

Undeploy a Kathara collision domain. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link):  A Kathara collision domain object. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the collision domain specified is not associated to any network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L179"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.undeploy_machine`

```python
undeploy_machine(
    machine: Kathara.model.Machine.Machine,
    keep_links: bool = False
) → None
```

Undeploy a Kathara device. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A Kathara machine object. 
 - <b>`keep_links`</b> (bool):  Keep device's collision domains when undeploying. Default: False. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified machine is not associated to a network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L738"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.update_lab_from_api`

```python
update_lab_from_api(lab: Kathara.model.Lab.Lab) → None
```

Update the passed network scenario from API objects. 



**Args:**
 
 - <b>`lab`</b> (Lab):  The network scenario to update. 



**Raises:**
 
 - <b>`NotSupportedError`</b>:  Unable to update a running network scenario on Kubernetes. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesManager.py#L356"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.wipe`

```python
wipe(all_users: bool = False) → None
```

Undeploy all the running network scenarios. 



**Args:**
 
 - <b>`all_users`</b> (bool):  If false, undeploy only the current user network scenarios. If true, undeploy the  running network scenarios of all users. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
