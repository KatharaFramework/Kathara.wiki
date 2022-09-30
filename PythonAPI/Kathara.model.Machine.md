<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.model.Machine`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Machine`
A Kathara device. 

Contains information about the device and the API object to interact with the Manager. 



**Attributes:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  The Kathara network Scenario of the device. 
 - <b>`name`</b> (str):  The name of the device. 
 - <b>`interfaces`</b> (collection.OrderedDict[int, Kathara.model.Link]):  A list of the collision domains of the device. 
 - <b>`meta`</b> (Dict[str, Any]):  Keys are meta properties name, values are meta properties values. 
 - <b>`startup_commands`</b> (List[str]):  A list of commands to execute at the device startup. 
 - <b>`api_object`</b> (Any):  To interact with the current Kathara Manager. 
 - <b>`capabilities`</b> (List[str]):  The selected capabilities for the device. 
 - <b>`startup_path`</b> (str):  The path of the device startup file, if exists. 
 - <b>`shutdown_path`</b> (str):  The path of the device shutdown file, if exists. 
 - <b>`folder`</b> (str):  The path of the device folder, if exists. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L40"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.__init__`

```python
__init__(lab: 'LabPackage.Lab', name: str, **kwargs) → None
```

Create a new instance of a Kathara device. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  The Kathara network scenario of the new device. 
 - <b>`name`</b> (str):  The name of the device. 
 - <b>`**kwargs (Dict[str, Any])`</b>:  Specifies the optional parameters of the device. 



**Returns:**
 None 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L90"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.add_interface`

```python
add_interface(link: 'LinkPackage.Link', number: int = None) → None
```

Add an interface to the device attached to the specified collision domain. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link):  The Kathara collision domain to attach. 
 - <b>`number`</b> (int):  The number of the new interface. If it is None, the first free number is selected. 



**Returns:**
 None 



**Raises:**
 
 - <b>`MachineCollisionDomainConflictError`</b>:  If the interface number specified is already used on the device. 
 - <b>`MachineCollisionDomainConflictError`</b>:  If the device is already connected to the collision domain. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L139"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.add_meta`

```python
add_meta(name: str, value: Any) → None
```

Add a meta property to the device. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the property. 
 - <b>`value`</b> (Any):  The value of the property. 



**Returns:**
 None 



**Raises:**
 
 - <b>`MachineOptionError`</b>:  If the specified value is not valid for the specified property. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L213"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.check`

```python
check() → None
```

Sorts interfaces check if there are missing positions. 



**Returns:**
  None 



**Raises:**
 
 - <b>`NonSequentialMachineInterfaceError`</b>:  If there is a missing interface number. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L342"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_cpu`

```python
get_cpu(multiplier: int = 1) → Optional[int]
```

Get the CPU limit, multiplied by a specific multiplier. 

User should pass a float value ranging from 0 to max user CPUs. Try to take it from options, or device meta. Otherwise, return None. 



**Args:**
 
 - <b>`multiplier`</b> (int):  A numeric multiplier for the CPU limit value. 



**Returns:**
 
 - <b>`Optional[int]`</b>:  The CPU limit of the device. 



**Raises:**
 
 - <b>`MachineOptionError`</b>:  If the CPU value specified is not valid. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L306"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_image`

```python
get_image() → str
```

Get the image of the device, if defined in options or device meta. If not, use default one. 



**Returns:**
 
 - <b>`str`</b>:  The name of the device image. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L315"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_mem`

```python
get_mem() → str
```

Get memory limit, if defined in options. If not, use the value from device meta. Otherwise, return None. 



**Returns:**
 
 - <b>`str`</b>:  The memory limit of the device. 



**Raises:**
 
 - <b>`MachineOptionError`</b>:  If the memory value specified is not valid. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L381"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_num_terms`

```python
get_num_terms() → int
```

Get the number of terminal to be opened for the device. 



**Returns:**
 
 - <b>`int`</b>:  The number of terminal to be opened. 



**Raises:**
 
 - <b>`MachineOptionError`</b>:  If the terminals number value specified is not valid. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L370"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_ports`

```python
get_ports() → Optional[Dict[Tuple[int, str], int]]
```

Get the port mapping of the device. 



**Returns:**
 
 - <b>`Dict[(int, str), int]`</b>:  Keys are pairs (host_port, protocol), values specifies the guest_port. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L407"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.is_ipv6_enabled`

```python
is_ipv6_enabled() → bool
```

Check if IPv6 is enabled on the device. 



**Returns:**
 
 - <b>`bool`</b>:  True if it is enabled, else False. 



**Raises:**
 
 - <b>`MachineOptionError`</b>:  If the IPv6 value specified is not valid. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L232"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.pack_data`

```python
pack_data() → Optional[bytes]
```

Pack machine data into a .tar.gz file and returns the tar content as a byte array. 

While packing files, it also applies the win2linux patch in order to remove UTF-8 BOM. 



**Returns:**
 
 - <b>`bytes`</b>:  the tar content. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L118"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.remove_interface`

```python
remove_interface(link: 'LinkPackage.Link') → None
```

Disconnect the device from the specified collision domain. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link):  The Kathara collision domain to disconnect. 



**Returns:**
 None 



**Raises:**
 
 - <b>`MachineCollisionDomainConflictError`</b>:  If the device is not connected to the collision domain. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Machine.py#L422"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.update_meta`

```python
update_meta(args: Dict[str, Any]) → None
```

Update the device metas from a dict. 



**Args:**
 
 - <b>`args`</b> (Dict[str, Any]):  Keys are the meta properties names, values are the updated meta properties values. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
