<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesManager`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesManager`
Class responsible for interacting with Kubernetes API. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L27"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L322"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L141"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.connect_tty`

```python
connect_tty(
    lab_hash: str,
    machine_name: str,
    shell: str = None,
    logs: bool = False
) → None
```

Connect to a device in a running network scenario, using the specified shell. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`shell`</b> (str):  The name of the shell to use for connecting. 
 - <b>`logs`</b> (bool):  If True, print startup logs on stdout. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L176"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.copy_files`

```python
copy_files(
    machine: Kathara.model.Machine.Machine,
    guest_to_host: Dict[str, io.IOBase]
) → None
```

Copy files on a running device in the specified paths. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  A running device object. It must have the api_object field populated. 
 - <b>`guest_to_host`</b> (Dict[str, io.IOBase]):  A dict containing the device path as key and  fileobj to copy in path as value. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L34"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.deploy_lab`

```python
deploy_lab(
    lab: Kathara.model.Lab.Lab,
    selected_machines: Set[str] = None
) → None
```

Deploy a Kathara network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  A Kathara network scenario. 
 - <b>`selected_machines`</b> (Set[str]):  If not None, deploy only the specified devices. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L161"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.exec`

```python
exec(
    lab_hash: str,
    machine_name: str,
    command: str
) → Generator[Tuple[bytes, bytes], NoneType, NoneType]
```

Exec a command on a device in a running network scenario. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`command`</b> (str):  The command to exec on the device 



**Returns:**
 
 - <b>`Generator[Tuple[bytes, bytes]]`</b>:  A generator of tuples containing the stdout and stderr in bytes. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L214"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_formatted_lab_info`

```python
get_formatted_lab_info(
    lab_hash: str = None,
    machine_name: str = None,
    all_users: bool = False
) → str
```

Return a formatted string with the information about the running devices. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  If not None, return information of the corresponding network scenario. 
 - <b>`machine_name`</b> (str):  If not None, return information of the specified device. 
 - <b>`all_users`</b> (bool):  If True, return information about the device of all users. 



**Returns:**
 
 - <b>`str`</b>:  String containing devices info 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L290"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_formatted_machine_info`

```python
get_formatted_machine_info(
    machine_name: str,
    lab_hash: str = None,
    all_users: bool = False
) → str
```

Return formatted information of running devices with a specified name. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The device name. 
 - <b>`lab_hash`</b> (str):  If not None, search the device in the specified network scenario. 
 - <b>`all_users`</b> (bool):  If True, search the device among all the users devices. 



**Returns:**
 
 - <b>`str`</b>:  The formatted devices properties. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L342"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_formatted_manager_name`

```python
get_formatted_manager_name() → str
```

Return a formatted string containing the current manager name. 



**Returns:**
 
 - <b>`str`</b>:  A formatted string containing the current manager name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L194"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_lab_info`

```python
get_lab_info(
    lab_hash: str = None,
    machine_name: str = None,
    all_users: bool = False
) → Generator[Dict[str, Any], NoneType, NoneType]
```

Return information about the running devices. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  If not None, return information of the corresponding network scenario. 
 - <b>`machine_name`</b> (str):  If not None, return information of the specified device. 
 - <b>`all_users`</b> (bool):  If True, return information about the device of all users. 



**Returns:**
 
 - <b>`Generator[Dict[str, Any], None, None]`</b>:  A generator containing dicts containing device names as keys and their info as values. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L258"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_machine_api_object`

```python
get_machine_api_object(lab_hash: str, machine_name: str) → V1Pod
```

Return the corresponding API object of a running device in a network scenario. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. 
 - <b>`machine_name`</b> (str):  The name of the device. 



**Returns:**
 
 - <b>`client.V1Pod`</b>:  A Kubernetes PoD. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L271"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_machine_info`

```python
get_machine_info(
    machine_name: str,
    lab_hash: str = None,
    all_users: bool = False
) → List[Dict[str, Any]]
```

Return information of running devices with a specified name. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The device name. 
 - <b>`lab_hash`</b> (str):  If not None, search the device in the specified network scenario. 
 - <b>`all_users`</b> (bool):  If True, search the device among all the users devices. 



**Returns:**
 
 - <b>`List[Dict[str, Any]]`</b>:  A list of dicts containing the devices info. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L334"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_release_version`

```python
get_release_version() → str
```

Return the current manager version. 



**Returns:**
 
 - <b>`str`</b>:  The current manager version. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L74"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.undeploy_lab`

```python
undeploy_lab(lab_hash: str, selected_machines: Set[str] = None) → None
```

Undeploy a Kathara network scenario. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`selected_machines`</b> (Set[str]):  If not None, undeploy only the specified devices. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L63"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.update_lab`

```python
update_lab(lab: Kathara.model.Lab.Lab) → None
```

Update a running network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  A Kathara network scenario. 



**Raises:**
 
 - <b>`NotSupportedError`</b>:  "Unable to update a running lab." 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesManager.py#L123"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.wipe`

```python
wipe(all_users: bool = False) → None
```

Undeploy all the running network scenarios. 



**Args:**
 all_users (bool): If false, undeploy only the current user network scenarios. If true, undeploy the  running network scenarios of all users. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
