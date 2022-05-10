<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.Kathara`




**Global Variables**
---------------
- **AVAILABLE_MANAGERS**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L15"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Kathara`
Facade class for interacting with Kathara. It is a proxy for the selected Manager. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L33"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L283"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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
 
 - <b>`ConnectionError`</b>:  The image is not locally available and there is no connection to a remote image repository. 
 - <b>`Exception`</b>:  The image is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L99"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.connect_tty`

```python
connect_tty(
    machine_name: 'str',
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    shell: 'str' = None,
    logs: 'bool' = False
) → None
```

Connect to a device in a running network scenario, using the specified shell. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario where the device is deployed. 
 - <b>`lab_name`</b> (str):  The name of the network scenario where the device is deployed. 
 - <b>`shell`</b> (str):  The name of the shell to use for connecting. 
 - <b>`logs`</b> (bool):  If True, print startup logs on stdout. 



**Returns:**
 None 



**Raises:**
 
 - <b>`Exception`</b>:  You must specify a running network scenario hash or name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L136"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.copy_files`

```python
copy_files(machine: 'Machine', guest_to_host: 'Dict[str, io.IOBase]') → None
```

Copy files on a running device in the specified paths. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A running device object. It must have the api_object field populated. 
 - <b>`guest_to_host`</b> (Dict[str, io.IOBase]):  A dict containing the device path as key and  fileobj to copy in path as value. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L45"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.deploy_lab`

```python
deploy_lab(lab: 'Lab', selected_machines: 'Set[str]' = None) → None
```

Deploy a Kathara network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  A Kathara network scenario. 
 - <b>`selected_machines`</b> (Set[str]):  If not None, deploy only the specified devices. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L118"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.exec`

```python
exec(
    machine_name: 'str',
    command: 'str',
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None
) → Generator[Tuple[bytes, bytes], None, None]
```

Exec a command on a device in a running network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`command`</b> (str):  The command to exec on the device. 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario where the device is deployed. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario where the device is deployed. 



**Returns:**
 
 - <b>`Generator[Tuple[bytes, bytes]]`</b>:  A generator of tuples containing the stdout and stderr in bytes. 



**Raises:**
 
 - <b>`Exception`</b>:  You must specify a running network scenario hash or name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L314"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_available_managers_name`

```python
get_available_managers_name() → Dict[str, str]
```

Return a dict containing the available manager names. 



**Returns:**
 
 - <b>`Dict[str, str]`</b>:  keys are the manager names, values are the formatted manager names. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L306"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_formatted_manager_name`

```python
get_formatted_manager_name() → str
```

Return a formatted string containing the current manager name. 



**Returns:**
 
 - <b>`str`</b>:  A formatted string containing the current manager name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L21"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_instance`

```python
get_instance() → Kathara
```

Get an instance of Kathara. 



**Returns:**
 
 - <b>`Kathara`</b>:  instance of Kathara. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L180"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_link_api_object`

```python
get_link_api_object(
    link_name: 'str',
    lab_hash: 'str' = None,
    lab_name: 'str' = None,
    all_users: 'bool' = False
) → Any
```

Return the corresponding API object of a collision domain in a network scenario. 



**Args:**
 
 - <b>`link_name`</b> (str):  The name of the collision domain. 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name.  If None, lab_name should be set. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_name.  If None, lab_hash should be set. 
 - <b>`all_users`</b> (bool):  If True, return information about collision domains of all users. 



**Returns:**
 
 - <b>`Any`</b>:  API object of the collision domain specific for the current manager. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L262"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_link_stats`

```python
get_link_stats(
    link_name: 'str',
    lab_hash: 'str' = None,
    lab_name: 'str' = None,
    all_users: 'bool' = False
) → Generator[ILinkStats, None, None]
```

Return information of the specified deployed network in a specified network scenario. 



**Args:**
 
 - <b>`link_name`</b> (str):  If specified return all the networks with link_name. 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name.  If None, lab_name should be set. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_hash.  If None, lab_hash should be set. 
 - <b>`all_users`</b> (bool):  If True, return information about the networks of all users. 



**Returns:**
 
 - <b>`Generator[Dict[str, ILinkStats], None, None]`</b>:  A generator containing dicts that has API Object identifier as keys and ILinksStats objects as values. 



**Raises:**
 
 - <b>`Exception`</b>:  You must specify a running network scenario hash or name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L197"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_links_api_objects`

```python
get_links_api_objects(
    lab_hash: 'str' = None,
    lab_name: 'str' = None,
    all_users: 'bool' = False
) → List[Any]
```

Return API objects of collision domains in a network scenario. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`all_users`</b> (bool):  If True, return information about collision domains of all users. 



**Returns:**
 
 - <b>`List[Any]`</b>:  API objects of collision domains, specific for the current manager. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L246"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_links_stats`

```python
get_links_stats(
    lab_hash: 'str' = None,
    lab_name: 'str' = None,
    link_name: 'str' = None,
    all_users: 'bool' = False
) → Generator[Dict[str, ILinkStats], None, None]
```

Return information about deployed networks. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_hash. 
 - <b>`link_name`</b> (str):  If specified return all the networks with link_name. 
 - <b>`all_users`</b> (bool):  If True, return information about the networks of all users. 



**Returns:**
 
 - <b>`Generator[Dict[str, ILinkStats], None, None]`</b>:  A generator containing dicts that has API Object identifier as keys and ILinksStats objects as values. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L149"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_machine_api_object`

```python
get_machine_api_object(
    machine_name: 'str',
    lab_hash: 'str' = None,
    lab_name: 'str' = None,
    all_users: 'bool' = False
) → Any
```

Return the corresponding API object of a running device in a network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device. 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name.  If None, lab_name should be set. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_name.  If None, lab_hash should be set. 
 - <b>`all_users`</b> (bool):  If True, return information about devices of all users. 



**Returns:**
 
 - <b>`Any`</b>:  API object of the device specific for the current manager. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L226"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_machine_stats`

```python
get_machine_stats(
    machine_name: 'str',
    lab_hash: 'str' = None,
    lab_name: 'str' = None,
    all_users: 'bool' = False
) → Generator[IMachineStats, None, None]
```

Return information of the specified device in a specified network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The device name. 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name.  If None, lab_name should be set. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_hash.  If None, lab_hash should be set. 
 - <b>`all_users`</b> (bool):  If True, search the device among all the users devices. 



**Returns:**
 
 - <b>`IMachineStats`</b>:  IMachineStats object containing the device info. 



**Raises:**
 
 - <b>`Exception`</b>:  You must specify a running network scenario hash or name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L166"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_machines_api_objects`

```python
get_machines_api_objects(
    lab_hash: 'str' = None,
    lab_name: 'str' = None,
    all_users: 'bool' = False
) → List[Any]
```

Return API objects of running devices. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`all_users`</b> (bool):  If True, return information about devices of all users. 



**Returns:**
 
 - <b>`List[Any]`</b>:  API objects of devices, specific for the current manager. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L210"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_machines_stats`

```python
get_machines_stats(
    lab_hash: 'str' = None,
    lab_name: 'str' = None,
    machine_name: 'str' = None,
    all_users: 'bool' = False
) → Generator[Dict[str, IMachineStats], None, None]
```

Return information about the running devices. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_hash. 
 - <b>`machine_name`</b> (str):  If specified return all the devices with machine_name. 
 - <b>`all_users`</b> (bool):  If True, return information about the device of all users. 



**Returns:**
 
 - <b>`Generator[Dict[str, IMachineStats], None, None]`</b>:  A generator containing dicts that has API Object identifier as keys and IMachineStats objects as values. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L298"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.get_release_version`

```python
get_release_version() → str
```

Return the current manager version. 



**Returns:**
 
 - <b>`str`</b>:  The current manager version. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L68"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.undeploy_lab`

```python
undeploy_lab(
    lab_hash: 'Optional[str]' = None,
    lab_name: 'Optional[str]' = None,
    selected_machines: 'Optional[Set[str]]' = None
) → None
```

Undeploy a Kathara network scenario. 



**Args:**
 
 - <b>`lab_hash`</b> (Optional[str]):  The hash of the network scenario. Can be used as an alternative to lab_name.  If None, lab_name should be set. 
 - <b>`lab_name`</b> (Optional[str]):  The name of the network scenario. Can be used as an alternative to lab_hash.  If None, lab_hash should be set. 
 - <b>`selected_machines`</b> (Optional[Set[str]]):  If not None, undeploy only the specified devices. 



**Returns:**
 None 



**Raises:**
 
 - <b>`Exception`</b>:  You must specify a running network scenario hash or name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L57"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Kathara.update_lab`

```python
update_lab(lab: 'Lab') → None
```

Update a running network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  A Kathara network scenario. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/Kathara.py#L87"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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
