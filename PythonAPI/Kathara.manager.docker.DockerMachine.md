<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerMachine`




**Global Variables**
---------------
- **BRIDGE_LINK_NAME**
- **MACHINE_CAPABILITIES**
- **RP_FILTER_NAMESPACE**
- **STARTUP_COMMANDS**
- **SHUTDOWN_COMMANDS**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L103"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerMachine`
The class responsible for deploying Kathara devices as Docker container and interact with them. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L107"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.__init__`

```python
__init__(
    client: docker.client.DockerClient,
    docker_image: Kathara.manager.docker.DockerImage.DockerImage
) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L554"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.connect`

```python
connect(
    lab_hash: str,
    machine_name: str,
    user: str = None,
    shell: str = None,
    logs: bool = False,
    wait: Union[bool, Tuple[int, float]] = True
) → None
```

Open a stream to the Docker container specified by machine_name using the specified shell. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario containing the device. 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`user`</b> (str):  The name of a current user on the host. 
 - <b>`shell`</b> (str):  The path to the desired shell. 
 - <b>`logs`</b> (bool):  If True, print the logs of the startup command. 
 - <b>`wait`</b> (Union[bool, Tuple[int, float]]):  If True, wait indefinitely until the end of the startup commands  execution before giving control to the user. If a tuple is provided, the first value indicates the  number of retries before stopping waiting and the second value indicates the time interval to wait  for each retry. Default is True. 



**Returns:**
 None 



**Raises:**
 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 
 - <b>`ValueError`</b>:  If the wait values is neither a boolean nor a tuple, or an invalid tuple. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L344"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.connect_interface`

```python
connect_interface(
    machine: Kathara.model.Machine.Machine,
    interface: Kathara.model.Interface.Interface
) → None
```

Connect the Docker container representing the machine to a specified collision domain. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  A Kathara device. 
 - <b>`interface`</b> (Kathara.model.Interface.Interface):  A Kathara interface object. 



**Returns:**
 None 



**Raises:**
 
 - <b>`DockerPluginError`</b>:  If Kathara has been left in an inconsistent state. 
 - <b>`APIError`</b>:  If the Docker APIs return an error. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L854"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.copy_files`

```python
copy_files(
    machine_api_object: docker.models.containers.Container,
    path: str,
    tar_data: bytes
) → None
```

Copy the files contained in tar_data in the Docker container path specified by the machine_api_object. 



**Args:**
 
 - <b>`machine_api_object`</b> (docker.models.containers.Container):  A Docker container. 
 - <b>`path`</b> (str):  The path of the container where copy the tar_data. 
 - <b>`tar_data`</b> (bytes):  The data to copy in the container. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L189"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.create`

```python
create(machine: Kathara.model.Machine.Machine) → None
```

Create a Docker container representing the device and assign it to machine.api_object. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  A Kathara device. 



**Returns:**
 None 



**Raises:**
 
 - <b>`MachineAlreadyExistsError`</b>:  If a device with the name specified already exists. 
 - <b>`APIError`</b>:  If the Docker APIs return an error. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L112"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.deploy_machines`

```python
deploy_machines(
    lab: Kathara.model.Lab.Lab,
    selected_machines: Set[str] = None,
    excluded_machines: Set[str] = None
) → None
```

Deploy all the network scenario devices as Docker containers. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 
 - <b>`selected_machines`</b> (Set[str]):  A set containing the name of the devices to deploy. 
 - <b>`excluded_machines`</b> (Set[str]):  A set containing the name of the devices to exclude. 



**Returns:**
 None 



**Raises:**
 
 - <b>`PrivilegeError`</b>:  If the privileged mode is active and the user does not have root privileges. 
 - <b>`InvocationError`</b>:  If both `selected_machines` and `excluded_machines` are specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L377"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.disconnect_from_link`

```python
disconnect_from_link(
    machine: Kathara.model.Machine.Machine,
    link: Kathara.model.Link.Link
) → None
```

Disconnect the Docker container representing the machine from a specified collision domain. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A Kathara device. 
 - <b>`link`</b> (Kathara.model.Link):  A Kathara collision domain object. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L656"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.exec`

```python
exec(
    lab_hash: str,
    machine_name: str,
    command: Union[str, List],
    user: str = None,
    tty: bool = True,
    wait: Union[bool, Tuple[int, float]] = False,
    stream: bool = True
) → Union[Generator[Tuple[bytes, bytes], NoneType, NoneType], Tuple[bytes, bytes, int]]
```

Execute the command on the Docker container specified by the lab_hash and the machine_name. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario containing the device. 
 - <b>`machine_name`</b> (str):  The name of the device. 
 - <b>`user`</b> (str):  The name of a current user on the host. 
 - <b>`command`</b> (Union[str, List]):  The command to execute. 
 - <b>`tty`</b> (bool):  If True, open a new tty. 
 - <b>`wait`</b> (Union[bool, Tuple[int, float]]):  If True, wait indefinitely until the end of the startup commands  execution before executing the command. If a tuple is provided, the first value indicates the  number of retries before stopping waiting and the second value indicates the time interval to  wait for each retry. Default is False. 
 - <b>`stream`</b> (bool):  If True, return a generator object containing the stdout and the stderr of the command.  If False, returns a tuple containing the complete stdout, the stderr, and the return code of the command. 



**Returns:**
 
 - <b>`Union[Generator[Tuple[bytes, bytes]], Tuple[bytes, bytes, int]]`</b>:  A generator of tuples containing the stdout and stderr in bytes or a tuple containing the stdout, the stderr and the return code of the command. 



**Raises:**
 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 
 - <b>`MachineBinaryError`</b>:  If the binary of the command is not found. 
 - <b>`ValueError`</b>:  If the wait values is neither a boolean nor a tuple, or an invalid tuple. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L942"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.get_container_name`

```python
get_container_name(name: str, lab_hash: str) → str
```

Return the name of a Docker container. 



**Args:**
 
 - <b>`name`</b> (str):  The name of a Kathara device. 
 - <b>`lab_hash`</b> (str):  The hash of a running scenario. 



**Returns:**
 
 - <b>`str`</b>:  The name of the Docker container in the format "|dev_prefix|_|username_prefix|_|name|_|lab_hash|". 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L868"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.get_machines_api_objects_by_filters`

```python
get_machines_api_objects_by_filters(
    lab_hash: str = None,
    machine_name: str = None,
    user: str = None
) → List[docker.models.containers.Container]
```

Return the Docker containers objects specified by lab_hash and user. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the devices in the scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. If specified, return the specified container of the scenario. 
 - <b>`user`</b> (str):  The name of a user on the host. If specified, return only the containers of the user. 



**Returns:**
 
 - <b>`List[docker.models.containers.Container]`</b>:  A list of Docker containers objects. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L890"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.get_machines_stats`

```python
get_machines_stats(
    lab_hash: str = None,
    machine_name: str = None,
    user: str = None
) → Generator[Dict[str, Kathara.manager.docker.stats.DockerMachineStats.DockerMachineStats], NoneType, NoneType]
```

Return a generator containing the Docker devices' stats. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the stats of the devices in the  scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. If specified, return the specified device stats. 
 - <b>`user`</b> (str):  The name of a user on the host. If specified, return only the stats of the specified user. 



**Returns:**
 
 - <b>`Generator[Dict[str, DockerMachineStats], None, None]`</b>:  A generator containing device names as keys and DockerMachineStats as values. 



**Raises:**
 
 - <b>`PrivilegeError`</b>:  If user param is None and the user does not have root privileges. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L393"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.start`

```python
start(machine: Kathara.model.Machine.Machine) → None
```

Start the Docker container representing the device. 

Connect the container to the networks, run the startup commands and open a terminal (if requested). 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  A Kathara device. 



**Returns:**
  None 



**Raises:**
 
 - <b>`MountDeniedError`</b>:  If the host drive is not shared with Docker. 
 - <b>`DockerPluginError`</b>:  If Kathara has been left in an inconsistent state. 
 - <b>`APIError`</b>:  If the Docker APIs return an error. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L486"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.undeploy`

```python
undeploy(
    lab_hash: str,
    selected_machines: Set[str] = None,
    excluded_machines: Set[str] = None
) → None
```

Undeploy the devices contained in the network scenario defined by the lab_hash. 

If a set of selected_machines is specified, undeploy only the specified devices. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`selected_machines`</b> (Set[str]):  A set containing the name of the devices to undeploy. 
 - <b>`excluded_machines`</b> (Set[str]):  A set containing the name of the devices to exclude. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If both `selected_machines` and `excluded_machines` are specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerMachine.py#L523"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.wipe`

```python
wipe(user: str = None) → None
```

Undeploy all the running devices of the specified user. If user is None, it undeploy all the running devices. 



**Args:**
 
 - <b>`user`</b> (str):  The name of a current user on the host. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
