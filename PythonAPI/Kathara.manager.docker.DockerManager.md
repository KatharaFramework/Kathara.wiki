<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerManager.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerManager`





---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerManager.py#L33"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `check_docker_status`

```python
check_docker_status(method)
```

Decorator function to check if Docker daemon is running properly. 


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerManager.py#L55"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerManager`
The class responsible to interact between Kathara and the Docker APIs. 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerManager.py#L353"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.connect_tty_obj`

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerManager.py#L418"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.exec_obj`

```python
exec_obj(
    machine: Kathara.model.Machine.Machine,
    command: Union[List[str], str],
    wait: Union[bool, Tuple[int, float]] = False,
    stream: bool = True
) → Union[Generator[Tuple[bytes, bytes], NoneType, NoneType], Tuple[bytes, bytes, int]]
```

Exec a command on a device in a running network scenario. 



**Args:**
 
 - <b>`machine`</b> (Machine):  The device to connect. 
 - <b>`command`</b> (Union[List[str], str]):  The command to exec on the device. 
 - <b>`wait`</b> (Union[bool, Tuple[int, float]]):  If True, wait indefinitely until the end of the startup commands  execution before executing the command. If a tuple is provided, the first value indicates the  number of retries before stopping waiting and the second value indicates the time interval to wait  for each retry. Default is False. 
 - <b>`stream`</b> (bool):  If True, return a generator object containing the command output. If False,  returns a tuple containing the complete stdout, the stderr, and the return code of the command. 



**Returns:**
 
 - <b>`Union[Generator[Tuple[bytes, bytes]], Tuple[bytes, bytes, int]]`</b>:  A generator of tuples containing the stdout  and stderr in bytes or a tuple containing the stdout, the stderr and the return code of the command. 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified device is not associated to any network scenario. 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 
 - <b>`MachineBinaryError`</b>:  If the binary of the command is not found. 
 - <b>`ValueError`</b>:  If the wait values is neither a boolean nor a tuple, or an invalid tuple. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerManager.py#L957"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.get_formatted_manager_name`

```python
get_formatted_manager_name() → str
```

Return a formatted string containing the current manager name. 



**Returns:**
 
 - <b>`str`</b>:  A formatted string containing the current manager name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerManager.py#L911"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.get_link_stats_obj`

```python
get_link_stats_obj(
    link: Kathara.model.Link.Link,
    all_users: bool = False
) → Generator[Optional[Kathara.manager.docker.stats.DockerLinkStats.DockerLinkStats], NoneType, NoneType]
```

Return information of the specified deployed network in a specified network scenario. 



**Args:**
 
 - <b>`link`</b> (Link):  The collision domain for which statistics are requested. 
 - <b>`all_users`</b> (bool):  If True, return information about the networks of all users. 



**Returns:**
 
 - <b>`Generator[Optional[ILinkStats], None, None]`</b>:  A generator containing the ILinkStats object with the network info. Returns None if the network is not found. 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified device is not associated to any network scenario. 
 - <b>`PrivilegeError`</b>:  If all_users is True and the user does not have root privileges. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerManager.py#L818"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.get_machine_stats_obj`

```python
get_machine_stats_obj(
    machine: Kathara.model.Machine.Machine,
    all_users: bool = False
) → Generator[Optional[Kathara.manager.docker.stats.DockerMachineStats.DockerMachineStats], NoneType, NoneType]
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
 - <b>`PrivilegeError`</b>:  If all_users is True and the user does not have root privileges. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
