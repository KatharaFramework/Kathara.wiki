<!-- markdownlint-disable -->

<a href="../scripts/pydoc/Kathara/model/Lab#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.model.Lab`






---

<a href="../scripts/pydoc/Kathara/model/Lab/Lab#L12"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Lab`
A Kathara network scenario, containing information about devices and collision domains. 



**Attributes:**
 
 - <b>`name`</b> (str):  The name of the network scenario. 
 - <b>`description`</b> (str):  A short description of the network scenario. 
 - <b>`version`</b> (str):  The version of the network scenario. 
 - <b>`author`</b> (str):  The author of the network scenario. 
 - <b>`email`</b> (str):  The email of the author of the network scenario. 
 - <b>`web`</b> (str):  The web address of the author of the network scenario. 
 - <b>`path`</b> (str):  The path of the network scenario, if exists. 
 - <b>`hash`</b> (str):  The hash identifier of the network scenario. 
 - <b>`machines`</b> (Dict[str, Kathara.model.Machine]):  The devices of the network scenario. Keys are device names, Values  are Kathara device objects. 
 - <b>`links`</b> (Dict[str, Kathara.model.Link]):  The collision domains of the network scenario.  Keys are collision domains names, Values are Kathara collision domain objects. 
 - <b>`general_options`</b> (Dict[str, Any]):  Keys are option names, values are option values. 
 - <b>`has_dependencies`</b> (bool):  True if there are dependencies among the devices boot. shared_startup_path(str) The path of the shared startup file, if exists. shared_shutdown_path(str) The path of the shared shutdown file, if exists. shared_folder(str) The path of the shared folder, if exists. 

<a href="../scripts/pydoc/Kathara/model/Lab/__init__#L39"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.__init__`

```python
__init__(name: Optional[str], path: str = None) → None
```

Create a new instance of a Kathara network scenario. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the network scenario. 
 - <b>`path`</b> (str):  The path to the network scenario directory, if exists. 



**Returns:**
 None 




---

<a href="../scripts/pydoc/Kathara/model/Lab/add_option#L256"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="../scripts/pydoc/Kathara/model/Lab/apply_dependencies#L172"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="../scripts/pydoc/Kathara/model/Lab/assign_meta_to_machine#L104"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.assign_meta_to_machine`

```python
assign_meta_to_machine(
    machine_name: str,
    meta_name: str,
    meta_value: str
) → None
```

Assign a meta information to the specified device. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of the device. 
 - <b>`meta_name`</b> (str):  The name of the meta property. 
 - <b>`meta_value`</b> (str):  The value of the meta property. 



**Returns:**
 None 



**Raises:**
 
 - <b>`MachineOptionError`</b>:  If invalid values are specified for meta properties. 

---

<a href="../scripts/pydoc/Kathara/model/Lab/attach_external_links#L123"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

---

<a href="../scripts/pydoc/Kathara/model/Lab/check_integrity#L141"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.check_integrity`

```python
check_integrity() → None
```

Check the if the network interfaces numbers of all the devices in the network scenario are correctly assigned. 

---

<a href="../scripts/pydoc/Kathara/model/Lab/connect_machine_to_link#L83"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.connect_machine_to_link`

```python
connect_machine_to_link(
    machine_name: str,
    link_name: str,
    machine_iface_number: int = None
) → None
```

Connect the specified device to the specified collision domain. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The device name. 
 - <b>`link_name`</b> (str):  The collision domain name. 
 - <b>`machine_iface_number`</b> (int):  The number of the device interface to connect. If it is None, the first free  number is used. 



**Returns:**
 None 



**Raises:**
 
 - <b>`Exception`</b>:  If an already used interface number is specified. 

---

<a href="../scripts/pydoc/Kathara/model/Lab/create_shared_folder#L224"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.create_shared_folder`

```python
create_shared_folder() → None
```

If the network scenario has a directory, create the network scenario shared folder. 



**Returns:**
  None 



**Raises:**
 
 - <b>`Exception`</b>:  The shared folder is a Symlink, delete it. 
 - <b>`OSError`</b>:  Permission error. 

---

<a href="../scripts/pydoc/Kathara/model/Lab/get_or_new_link#L209"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.get_or_new_link`

```python
get_or_new_link(name: str) → Link
```

Get the specified collision domain. If it not exists, create and add it to the collision domains list. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the collision domain. 



**Returns:**
 
 - <b>`Kathara.model.Link`</b>:  A Kathara collision domain. 

---

<a href="../scripts/pydoc/Kathara/model/Lab/get_or_new_machine#L192"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.get_or_new_machine`

```python
get_or_new_machine(name: str, **kwargs: Dict[str, Any]) → Machine
```

Get the specified device. If it not exists, create and add it to the devices list. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the device 
 - <b>`**kwargs (Dict[str, Any])`</b>:  Contains device meta information.  Keys are meta property names, values are meta property values. 



**Returns:**
 
 - <b>`Kathara.model.Machine`</b>:  A Kathara device. 

---

<a href="../scripts/pydoc/Kathara/model/Lab/has_path#L247"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.has_path`

```python
has_path() → bool
```

Check if the network scenario has a directory. 



**Returns:**
 
 - <b>`bool`</b>:  True if it self.path is not None, else False. 

---

<a href="../scripts/pydoc/Kathara/model/Lab/intersect_machines#L148"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Lab.intersect_machines`

```python
intersect_machines(selected_machines: Union[List[str], Set[str]]) → None
```

Delete network scenario devices and collision domains not in selected devices. It has side effect on the current network scenario. 



**Args:**
 
 - <b>`selected_machines`</b> (Set[str]):  A set with selected devices names. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
