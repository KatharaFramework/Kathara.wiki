<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.Kathara`




**Global Variables**
---------------
- **AVAILABLE_MANAGERS**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L18"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Kathara`
Facade class for interacting with Kathara. It is a proxy for the selected Manager. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L39"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L575"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.check_image`

```python
check_image(image_name: 'str') → None
```

Check if the specified image is valid. 



**Args:**
 
 - <b>`image_name`</b> (str):  The name of the image 



**Returns:**
 None 



**Raises:**
 
 - <b>`ConnectionError`</b>:  If the image is not locally available and there is no connection to a  remote image repository. 
 - <b>`ImageNotFoundError`</b>:  If the image is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L93"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.connect_machine_to_link`

```python
connect_machine_to_link(
    machine: 'Machine',
    link: 'Link',
    mac_address: 'Optional[str]' = None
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
 
 - <b>`LabNotFoundError`</b>:  If the device specified is not associated to any network scenario. 
 - <b>`LabNotFoundError`</b>:  If the collision domain is not associated to any network scenario. 
 - <b>`MachineCollisionDomainConflictError`</b>:  If the device is already connected to the collision domain. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L195"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.connect_tty`

```python
connect_tty(
    machine_name: 'str',
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    shell: 'str' = None,
    logs: 'bool' = False,
    wait: 'Union[bool, Tuple[int, float]]' = True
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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L223"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.connect_tty_obj`

```python
connect_tty_obj(
    machine: 'Machine',
    shell: 'str' = None,
    logs: 'bool' = False,
    wait: 'Union[bool, Tuple[int, float]]' = True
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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L301"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.copy_files`

```python
copy_files(
    machine: 'Machine',
    guest_to_host: 'Dict[str, Union[str, io.IOBase]]'
) → None
```

Copy files on a running device in the specified paths. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A running device object. It must have the api_object field populated. 
 - <b>`guest_to_host`</b> (Dict[str, Union[str, io.IOBase]]):  A dict containing the device path as key and a  fileobj to copy in path as value or a path to a file. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L79"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.deploy_lab`

```python
deploy_lab(
    lab: 'Lab',
    selected_machines: 'Optional[Set[str]]' = None,
    excluded_machines: 'Optional[Set[str]]' = None
) → None
```

Deploy a Kathara network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  A Kathara network scenario. 
 - <b>`selected_machines`</b> (Optional[Set[str]]):  If not None, deploy only the specified devices. 
 - <b>`excluded_machines`</b> (Optional[Set[str]]):  If not None, exclude devices from being deployed. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L65"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.deploy_link`

```python
deploy_link(link: 'Link') → None
```

Deploy a Kathara collision domain. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link):  A Kathara collision domain object. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the collision domain is not associated to any network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L51"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.deploy_machine`

```python
deploy_machine(machine: 'Machine') → None
```

Deploy a Kathara device. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A Kathara machine object. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified device is not associated to any network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L111"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.disconnect_machine_from_link`

```python
disconnect_machine_from_link(
    machine: 'Machine',
    link: 'Link',
    keep_link: 'bool' = False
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
 
 - <b>`LabNotFoundError`</b>:  If the device specified is not associated to any network scenario. 
 - <b>`LabNotFoundError`</b>:  If the collision domain is not associated to any network scenario. 
 - <b>`MachineCollisionDomainConflictError`</b>:  If the device is not connected to the collision domain. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L244"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.exec`

```python
exec(
    machine_name: 'str',
    command: 'Union[List[str], str]',
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    wait: 'Union[bool, Tuple[int, float]]' = False,
    stream: 'bool' = True
) → Union[IExecStream, Tuple[bytes, bytes, int]]
```

Exec a command on a device in a running network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`command`</b> (Union[List[str], str]):  The command to exec on the device. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`wait`</b> (Union[bool, Tuple[int, float]]):  If True, wait indefinitely until the end of the startup commands  execution before executing the command. If a tuple is provided, the first value indicates the  number of retries before stopping waiting and the second value indicates the time interval to wait  for each retry. Default is False. 
 - <b>`stream`</b> (bool):  If True, return an IExecStream object. If False,  returns a tuple containing the complete stdout, the stderr, and the return code of the command. 



**Returns:**
 
 - <b>`Union[IExecStream, Tuple[bytes, bytes, int]]`</b>:  An IExecStream object or a tuple containing the stdout, the stderr and the return code of the command. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 
 - <b>`MachineBinaryError`</b>:  If the binary of the command is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L276"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.exec_obj`

```python
exec_obj(
    machine: 'Machine',
    command: 'Union[List[str], str]',
    wait: 'Union[bool, Tuple[int, float]]' = False,
    stream: 'bool' = True
) → Union[IExecStream, Tuple[bytes, bytes, int]]
```

Exec a command on a device in a running network scenario. 



**Args:**
 
 - <b>`machine`</b> (Machine):  The device to connect. 
 - <b>`command`</b> (Union[List[str], str]):  The command to exec on the device. 
 - <b>`wait`</b> (Union[bool, Tuple[int, float]]):  If True, wait indefinitely until the end of the startup commands  execution before executing the command. If a tuple is provided, the first value indicates the  number of retries before stopping waiting and the second value indicates the time interval to wait  for each retry. Default is False. 
 - <b>`stream`</b> (bool):  If True, return an IExecStream object. If False,  returns a tuple containing the complete stdout, the stderr, and the return code of the command. 



**Returns:**
 
 - <b>`Union[IExecStream, Tuple[bytes, bytes, int]]`</b>:  An IExecStream object or a tuple containing the stdout, the stderr and the return code of the command. 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the specified device is not associated to any network scenario. 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 
 - <b>`MachineBinaryError`</b>:  If the binary of the command is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L607"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_available_managers_name`

```python
get_available_managers_name() → Dict[str, str]
```

Return a dict containing the available manager names. 



**Returns:**
 
 - <b>`Dict[str, str]`</b>:  keys are the manager names, values are the formatted manager names. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L599"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_formatted_manager_name`

```python
get_formatted_manager_name() → str
```

Return a formatted string containing the current manager name. 



**Returns:**
 
 - <b>`str`</b>:  A formatted string containing the current manager name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L24"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_instance`

```python
get_instance() → Kathara
```

Get an instance of Kathara. 



**Returns:**
 
 - <b>`Kathara`</b>:  instance of Kathara. 



**Raises:**
 
 - <b>`InstantiationError`</b>:  If two instances of the class are created. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L415"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_lab_from_api`

```python
get_lab_from_api(
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None
) → Lab
```

Return the network scenario (specified by the hash or name), building it from API objects. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name. If None, lab_name should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash. If None, lab_hash should be set. 



**Returns:**
 
 - <b>`Lab`</b>:  The built network scenario. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L371"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_link_api_object`

```python
get_link_api_object(
    link_name: 'str',
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    all_users: 'bool' = False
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
 
 - <b>`Any`</b>:  API object of the collision domain specific for the current manager. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 
 - <b>`LinkNotFoundError`</b>:  If the collision domain is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L533"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_link_stats`

```python
get_link_stats(
    link_name: 'str',
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    all_users: 'bool' = False
) → Generator[Optional[ILinkStats], None, None]
```

Return information of the specified deployed network in a specified network scenario. 



**Args:**
 
 - <b>`link_name`</b> (str):  The name of the collision domain for which statistics are requested. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`all_users`</b> (bool):  If True, return information about the networks of all users. 



**Returns:**
 
 - <b>`Generator[Optional[ILinkStats], None, None]`</b>:  A generator containing the ILinkStats object with the network info. Returns None if the network is not found. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 
 - <b>`PrivilegeError`</b>:  If all_users is True and the user does not have root privileges. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L558"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_link_stats_obj`

```python
get_link_stats_obj(
    link: 'Link',
    all_users: 'bool' = False
) → Generator[Optional[ILinkStats], None, None]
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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L394"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_links_api_objects`

```python
get_links_api_objects(
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    all_users: 'bool' = False
) → List[Any]
```

Return API objects of collision domains in a network scenario. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. 
 - <b>`all_users`</b> (bool):  If True, return information about collision domains of all users. 



**Returns:**
 
 - <b>`List[Any]`</b>:  API objects of collision domains, specific for the current manager. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L509"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_links_stats`

```python
get_links_stats(
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    link_name: 'str' = None,
    all_users: 'bool' = False
) → Generator[Dict[str, ILinkStats], None, None]
```

Return information about deployed networks. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. 
 - <b>`link_name`</b> (str):  If specified return all the networks with link_name. 
 - <b>`all_users`</b> (bool):  If True, return information about the networks of all users. 



**Returns:**
 
 - <b>`Generator[Dict[str, ILinkStats], None, None]`</b>:  A generator containing dicts that has API Object identifier as keys and ILinksStats objects as values. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash, name or object is not specified. 
 - <b>`PrivilegeError`</b>:  If all_users is True and the user does not have root privileges. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L327"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_machine_api_object`

```python
get_machine_api_object(
    machine_name: 'str',
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    all_users: 'bool' = False
) → Any
```

Return the corresponding API object of a running device in a network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`all_users`</b> (bool):  If True, return information about devices of all users. 



**Returns:**
 
 - <b>`Any`</b>:  API object of the device specific for the current manager. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 
 - <b>`MachineNotFoundError`</b>:  If the specified device is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L465"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_machine_stats`

```python
get_machine_stats(
    machine_name: 'str',
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    all_users: 'bool' = False
) → Generator[Optional[IMachineStats], None, None]
```

Return information of the specified device in a specified network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device for which statistics are requested. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. If None, lab_name or lab should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. If None, lab_hash or lab should be set. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. If None, lab_hash or lab_name should be set. 
 - <b>`all_users`</b> (bool):  If True, search the device among all the users devices. 



**Returns:**
 
 - <b>`Generator[Optional[IMachineStats], None, None]`</b>:  A generator containing the IMachineStats object with the device info. Returns None if the device is not found. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If more than one param among lab_hash, lab_name and lab is specified. 
 - <b>`PrivilegeError`</b>:  If all_users is True and the user does not have root privileges. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L490"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_machine_stats_obj`

```python
get_machine_stats_obj(
    machine: 'Machine',
    all_users: 'bool' = False
) → Generator[Optional[IMachineStats], None, None]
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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L350"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_machines_api_objects`

```python
get_machines_api_objects(
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    all_users: 'bool' = False
) → List[Any]
```

Return API objects of running devices. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. 
 - <b>`all_users`</b> (bool):  If True, return information about devices of all users. 



**Returns:**
 
 - <b>`List[Any]`</b>:  API objects of devices, specific for the current manager. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L440"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_machines_stats`

```python
get_machines_stats(
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    machine_name: 'str' = None,
    all_users: 'bool' = False
) → Generator[Dict[str, IMachineStats], None, None]
```

Return information about the running devices. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario.  Can be used as an alternative to lab_name and lab. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario.  Can be used as an alternative to lab_hash and lab. 
 - <b>`lab`</b> (Optional[Kathara.model.Lab]):  The network scenario object.  Can be used as an alternative to lab_hash and lab_name. 
 - <b>`machine_name`</b> (str):  If specified return all the devices with machine_name. 
 - <b>`all_users`</b> (bool):  If True, return information about the device of all users. 



**Returns:**
 
 - <b>`Generator[Dict[str, IMachineStats], None, None]`</b>:  A generator containing dicts that has API Object identifier as keys and IMachineStats objects as values. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If more than one param among lab_hash, lab_name and lab is specified. 
 - <b>`PrivilegeError`</b>:  If all_users is True and the user does not have root privileges. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L591"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_release_version`

```python
get_release_version() → str
```

Return the current manager version. 



**Returns:**
 
 - <b>`str`</b>:  The current manager version. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L314"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.retrieve_files`

```python
retrieve_files(machine: 'Machine', src: 'str', dst: 'str') → None
```

Copy files from a running device path to the host. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A running device object. It must have the api_object field populated. 
 - <b>`src`</b> (str):  The path of the file or folder to copy from the device. 
 - <b>`dst`</b> (str):  The destination path on the host. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L158"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.undeploy_lab`

```python
undeploy_lab(
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    lab: 'Optional[Lab]' = None,
    selected_machines: 'Optional[Set[str]]' = None,
    excluded_machines: 'Optional[Set[str]]' = None,
    selected_links: 'Optional[Set[str]]' = None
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
 
 - <b>`InvocationError`</b>:  If a running network scenario hash or name is not specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L144"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.undeploy_link`

```python
undeploy_link(link: 'Link') → None
```

Undeploy a Kathara collision domain. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link):  A Kathara collision domain object. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the collision domain is not associated to any network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L129"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.undeploy_machine`

```python
undeploy_machine(machine: 'Machine', keep_links: 'bool' = False) → None
```

Undeploy a Kathara device. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A Kathara machine object. 
 - <b>`keep_links`</b> (bool):  Keep device's collision domains when undeploying. Default: False. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LabNotFoundError`</b>:  If the device specified is not associated to any network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L432"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.update_lab_from_api`

```python
update_lab_from_api(lab: 'Lab') → None
```

Update the passed network scenario from API objects. 



**Args:**
 
 - <b>`lab`</b> (Lab):  The network scenario to update. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/Kathara.py#L183"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.wipe`

```python
wipe(all_users: 'bool' = False) → None
```

Undeploy all the running network scenarios. 



**Args:**
 
 - <b>`all_users`</b> (bool):  If false, undeploy only the current user network scenarios. If true, undeploy the  running network scenarios of all users. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
