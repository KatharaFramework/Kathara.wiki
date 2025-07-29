<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.model.Lab`




**Global Variables**
---------------
- **LAB_METADATA**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L21"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Lab`
A Kathara network scenario, containing information about devices and collision domains. 



**Attributes:**
 
 - <b>`name`</b> (str):  The name of the network scenario. 
 - <b>`description`</b> (str):  A short description of the network scenario. 
 - <b>`version`</b> (str):  The version of the network scenario. 
 - <b>`author`</b> (str):  The author of the network scenario. 
 - <b>`email`</b> (str):  The email of the author of the network scenario. 
 - <b>`web`</b> (str):  The web address of the author of the network scenario. 
 - <b>`hash`</b> (str):  The hash identifier of the network scenario. 
 - <b>`machines`</b> (Dict[str, Kathara.model.Machine]):  The devices of the network scenario. Keys are device names, Values  are Kathara device objects. 
 - <b>`links`</b> (Dict[str, Kathara.model.Link]):  The collision domains of the network scenario.  Keys are collision domains names, Values are Kathara collision domain objects. 
 - <b>`general_options`</b> (Dict[str, Any]):  The general options of the network scenario. 
 - <b>`global_machine_metadata`</b> (Dict[str, Any]):  Metadata to apply to all the devices of the network scenario at  the startup. 
 - <b>`has_dependencies`</b> (bool):  True if there are dependencies among the devices boot. 
 - <b>`shared_path`</b> (str):  Path to shared folder of the network scenario, if the network scenario has a real OS path. 
 - <b>`fs`</b> (fs.FS):  The filesystem of the network scenario. Contains files and configurations associated to it. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L46"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.__init__`

```python
__init__(name: Optional[str], path: Optional[str] = None) → None
```

Create a new instance of a Kathara network scenario. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the network scenario. 
 - <b>`path`</b> (str):  The path to the network scenario directory, if exists. 



**Returns:**
 None 


---

#### <kbd>property</kbd> Lab.name







---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L440"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.add_global_machine_metadata`

```python
add_global_machine_metadata(name: str, value: Any) → None
```

Add a global machine metadata to the network scenario. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the meta. 
 - <b>`value`</b> (Any):  The value of the meta. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L427"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.add_option`

```python
add_option(name: str, value: Any) → None
```

Add an option to the network scenario. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the option. 
 - <b>`value`</b> (Any):  The value of the option. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L236"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.apply_dependencies`

```python
apply_dependencies(dependencies: List[str]) → None
```

Order the list of devices of the network scenario to satisfy the boot dependencies. 



**Args:**
 
 - <b>`dependencies`</b> (List[str]):  If not empty, dependencies are applied. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L142"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.assign_meta_to_machine`

```python
assign_meta_to_machine(
    machine_name: str,
    meta_name: str,
    meta_value: str
) → Optional[Any]
```

Assign meta information to the specified device. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device. 
 - <b>`meta_name`</b> (str):  The name of the meta property. 
 - <b>`meta_value`</b> (str):  The value of the meta property. 



**Returns:**
 
 - <b>`Optional[Any]`</b>:  Previous value if meta was already assigned, None otherwise. 



**Raises:**
 
 - <b>`MachineOptionError`</b>:  If invalid values are specified for meta properties. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L160"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.attach_external_links`

```python
attach_external_links(
    external_links: Dict[str, List[Kathara.model.ExternalLink.ExternalLink]]
) → None
```

Attach external collision domains to the network scenario. 



**Args:**
 
 - <b>`external_links`</b> (Dict[Kathara.model.Link, List[Kathara.model.ExternalLink]]):  Keys are Link objects, values are ExternalLink objects. 



**Returns:**
 None 



**Raises:**
 
 - <b>`LinkNotFoundError`</b>:  If the external collision domain specified is not associated to the network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L180"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.check_integrity`

```python
check_integrity() → None
```

Check if the network interfaces numbers of all the devices in the network scenario are correctly assigned. 



**Returns:**
  None 



**Raises:**
 
 - <b>`NonSequentialMachineInterfaceError`</b>:  If there is a missing interface number in any device of the lab. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L118"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.connect_machine_obj_to_link`

```python
connect_machine_obj_to_link(
    machine: 'MachinePackage.Machine',
    link_name: str,
    machine_iface_number: int = None,
    mac_address: Optional[str] = None
) → InterfacePackage.Interface
```

Connect the specified device object to the specified collision domain. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine):  The device object. 
 - <b>`link_name`</b> (str):  The collision domain name. 
 - <b>`machine_iface_number`</b> (int):  The number of the device interface to connect. If it is None, the first free  number is used. 
 - <b>`mac_address`</b> (Optional[str]):  The MAC address to assign to the interface. 



**Returns:**
 
 - <b>`Kathara.model.Interface.Interface`</b>:  The interface object associated to the new interface.. 



**Raises:**
 
 - <b>`Exception`</b>:  If an already used interface number is specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L92"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.connect_machine_to_link`

```python
connect_machine_to_link(
    machine_name: str,
    link_name: str,
    machine_iface_number: int = None,
    mac_address: Optional[str] = None
) → Tuple[ForwardRef('MachinePackage.Machine'), ForwardRef('InterfacePackage.Interface')]
```

Connect the specified device to the specified collision domain. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The device name. 
 - <b>`link_name`</b> (str):  The collision domain name. 
 - <b>`machine_iface_number`</b> (int):  The number of the device interface to connect. If it is None, the first free  number is used. 
 - <b>`mac_address`</b> (Optional[str]):  The MAC address to assign to the interface. 



**Returns:**
 
 - <b>`Tuple[Kathara.model.Machine.Machine, Kathara.model.Interface.Interface]`</b>:  A tuple containing the Kathara  device and the interface object specified by their names. 



**Raises:**
 
 - <b>`Exception`</b>:  If an already used interface number is specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L398"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.create_shared_folder`

```python
create_shared_folder() → None
```

If the network scenario has a directory, create the network scenario shared folder. 



**Returns:**
  None 



**Raises:**
 
 - <b>`IOError`</b>:  If the shared folder is a Symlink, delete it. 
 - <b>`OSError`</b>:  If there is a permission error. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L348"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.get_link`

```python
get_link(name: str) → LinkPackage.Link
```

Get the specified collision domain. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the collision domain. 



**Returns:**
 
 - <b>`Kathara.model.Link`</b>:  A Kathara collision domain. 



**Raises:**
 
 - <b>`LinkNotFoundError`</b>:  If the specified link is not in the network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L214"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.get_links_from_machine_objs`

```python
get_links_from_machine_objs(
    machines: Union[List[ForwardRef('MachinePackage.Machine')], Set[ForwardRef('MachinePackage.Machine')]]
) → Set[str]
```

Return the name of the collision domains connected to the devices. 



**Args:**
 
 - <b>`machines`</b> (Union[List[str], Set[str]]):  A set or a list with selected devices names. 



**Returns:**
 
 - <b>`Set[str]`</b>:  A set of names of collision domains. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L194"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.get_links_from_machines`

```python
get_links_from_machines(machines: Union[List[str], Set[str]]) → Set[str]
```

Return the name of the collision domains connected to the devices. 



**Args:**
 
 - <b>`machines`</b> (Union[List[str], Set[str]]):  A set or a list with selected devices names. 



**Returns:**
 
 - <b>`Set[str]`</b>:  A set of names of collision domains. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L255"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.get_machine`

```python
get_machine(name: str) → MachinePackage.Machine
```

Get the specified device. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the device 



**Returns:**
 
 - <b>`Kathara.model.Machine`</b>:  A Kathara device. 



**Raises:**
 
 - <b>`MachineNotFoundError`</b>:  If the device is not in the network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L384"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.get_or_new_link`

```python
get_or_new_link(name: str) → LinkPackage.Link
```

Get the specified collision domain. If it not exists, create and add it to the collision domains list. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the collision domain. 



**Returns:**
 
 - <b>`Kathara.model.Link`</b>:  A Kathara collision domain. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L293"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.get_or_new_machine`

```python
get_or_new_machine(name: str, **kwargs) → MachinePackage.Machine
```

Get the specified device. If it not exists, create and add it to the devices list. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the device 
 - <b>`**kwargs`</b>:  Contains device meta information.  Keys are meta property names, values are meta property values. 



**Returns:**
 
 - <b>`Kathara.model.Machine`</b>:  A Kathara device. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L419"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.has_host_path`

```python
has_host_path() → bool
```

Check if the network scenario has a directory on the host. 



**Returns:**
 
 - <b>`bool`</b>:  True if network scenario has a path on the host filesystem, else False. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L475"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.has_link`

```python
has_link(link_name: str) → bool
```

Check if the specified collision domain is in the network scenario. 



**Args:**
 
 - <b>`link_name`</b> (str):  The name of the collision domain to search. 



**Returns:**
 
 - <b>`bool`</b>:  True if the collision domain is in the network scenario, else False. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L486"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.has_links`

```python
has_links(link_names: Set[str]) → bool
```

Check if the specified collision domains are in the network scenario. 



**Args:**
 
 - <b>`link_names`</b> (Set[str]):  A set of strings containing the names of the collision domains to search. 



**Returns:**
 
 - <b>`bool`</b>:  True if the collision domains are all in the network scenario, else False. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L453"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.has_machine`

```python
has_machine(machine_name: str) → bool
```

Check if the specified device is in the network scenario. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device to search. 



**Returns:**
 
 - <b>`bool`</b>:  True if the device is in the network scenario, else False. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L464"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.has_machines`

```python
has_machines(machine_names: Set[str]) → bool
```

Check if the specified devices are in the network scenario. 



**Args:**
 
 - <b>`machine_names`</b> (Set[str]):  A set of strings containing the names of the devices to search. 



**Returns:**
 
 - <b>`bool`</b>:  True if the devices are all in the network scenario, else False. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L365"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.new_link`

```python
new_link(name: str) → LinkPackage.Link
```

Create the collision domain and add it to the collision domains list. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the collision domain. 



**Returns:**
 
 - <b>`Kathara.model.Link`</b>:  A Kathara collision domain. 



**Raises:**
 
 - <b>`LinkAlreadyExistsError`</b>:  If the specified link is already in the network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L272"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.new_machine`

```python
new_machine(name: str, **kwargs) → MachinePackage.Machine
```

Create and add the device to the devices list. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the device 
 - <b>`**kwargs`</b>:  Contains device meta information.  Keys are meta property names, values are meta property values. 



**Returns:**
 
 - <b>`Kathara.model.Machine`</b>:  A Kathara device. 



**Raises:**
 
 - <b>`MachineAlreadyExistsError`</b>:  If the device is already in the network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Lab.py#L309"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.remove_machine`

```python
remove_machine(
    name: Optional[str] = None,
    machine: Optional[ForwardRef('MachinePackage.Machine')] = None,
    delete_fs: bool = False
) → None
```

Remove the device from the network scenario. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the device to remove. Can be used as an alternative to machine.  If None, machine should be set. 
 - <b>`machine`</b> (Kathara.model.Machine):  The device to remove. Can be used as an alternative to name.  If None, name should be set. 
 - <b>`delete_fs`</b> (bool):  If true, the files and folders associated to the device will be removed from fs. 
 - <b>`WARNING`</b>:  this option will delete the files and folders from the host if the fs is an `os` filesystem! 



**Raises:**
 
 - <b>`InvocationError`</b>:  If a device name or object is not specified. 
 - <b>`MachineNotFoundError`</b>:  If the device is not found in the network scenario. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
