<!-- markdownlint-disable -->

# <kbd>module</kbd> `Kathara.model.Lab`






---

## <kbd>class</kbd> `Lab`
A Kathara network scenario, containing information about devices and interfaces. 



**Attributes:**
 
 - <b>`name`</b> (str):  The name of the network scenario. 
 - <b>`description`</b> (str):  A short description of the network scenario. 
 - <b>`version`</b> (str):  The version of the network scenario. 
 - <b>`author`</b> (str):  The author of the network scenario. 
 - <b>`email`</b> (str):  The email of the author of the network scenario. 
 - <b>`web`</b> (str):  The web address of the author of the network scenario. 
 - <b>`path`</b> (str):  The path of the network scenario, if exists. 
 - <b>`hash`</b> (str):  The hash identifier of of the network scenario. 
 - <b>`machines`</b> (Dict[str, Kathara.model.Machine]):  The devices of the network scenario. Keys are device names, Values  are Kathara device object. 
 - <b>`links`</b> (Dict[str, Kathara.model.Link]):  The collision domains of the network scenario.  Keys are collision domains names, Values are Kathara collision domain object. 
 - <b>`general_options`</b> (Dict[str, Any]):  Keys are option name, values are option values. 
 - <b>`has_dependencies`</b> (bool):  True if there are dependencies among the devices boot. shared_startup_path(str) The path of the shared startup file, if exists. shared_shutdown_path(str) The path of the shared shutdown file, if exists. shared_folder(str) The path of the shared folder, if exists. 

### <kbd>method</kbd> `__init__`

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

### <kbd>method</kbd> `add_option`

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

### <kbd>method</kbd> `apply_dependencies`

```python
apply_dependencies(dependencies: List[str]) → None
```

Order the machines list of the network scenario to respect the boot dependencies. 



**Args:**
 
 - <b>`dependencies`</b> (List[str]):  If True, dependencies are applied. 



**Returns:**
 None 

---

### <kbd>method</kbd> `assign_meta_to_machine`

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

### <kbd>method</kbd> `attach_external_links`

```python
attach_external_links(external_links: Dict[str, ExternalLink]) → None
```

Attach external links to the network scenario. 



**Args:**
 
 - <b>`external_links`</b> (Dict[Kathara.model.Link, Kathara.model.ExternalLink]):  Keys are Link objects, values are ExternalLink objects. 



**Returns:**
 None 

---

### <kbd>method</kbd> `check_integrity`

```python
check_integrity() → None
```

Check the integrity of the image of all the devices in the network scenario. 

---

### <kbd>method</kbd> `connect_machine_to_link`

```python
connect_machine_to_link(
    machine_name: str,
    link_name: str,
    machine_iface_number: int = None
) → None
```

Connect the specified machine to the specified collision domain. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The device name. 
 - <b>`link_name`</b> (str):  The collision domain. 
 - <b>`machine_iface_number`</b> (int):  The number of the device interface to connect. If it is None, the fist free  number is used. 



**Returns:**
 None 



**Raises:**
 
 - <b>`Exception`</b>:  If an already used interface number is specified. 

---

### <kbd>method</kbd> `create_shared_folder`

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

### <kbd>method</kbd> `get_or_new_link`

```python
get_or_new_link(name: str) → Link
```

Get the specified collision domain. If it not exists, create and add it to the collision domains list. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the collision domain. 



**Returns:**
 
 - <b>`Kathara.model.Link`</b>:  A Kathara collision domain. 

---

### <kbd>method</kbd> `get_or_new_machine`

```python
get_or_new_machine(name: str, **kwargs: Dict[str, Any]) → Machine
```

Get the specified device. If it not exists, create and add it to the machines list. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the device 
 - <b>`**kwargs (Dict[str, Any])`</b>:  Contains device meta information.  Keys are meta property names, values are meta property values. 



**Returns:**
 
 - <b>`Kathara.model.Machine`</b>:  A Kathara device. 

---

### <kbd>method</kbd> `has_path`

```python
has_path() → bool
```

Check if the network scenario has a directory. 



**Returns:**
 
 - <b>`bool`</b>:  True if it self.path is not None, else False. 

---

### <kbd>method</kbd> `intersect_machines`

```python
intersect_machines(selected_machines: Union[List[str], Set[str]]) → None
```

Delete network scenario devices and collision domains not in selected devices, passed from command line. It has side effect on the current network scenario. 



**Args:**
 
 - <b>`selected_machines`</b> (Set[str]):  A set with selected devices names. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
