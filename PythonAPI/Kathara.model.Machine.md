<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.model.Machine`




**Global Variables**
---------------
- **MACHINE_CAPABILITIES**
- **ALLOWED_VOLUME_MODES**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L31"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Machine`
A Kathara device. 

Contains information about the device and the API object to interact with the Manager. 



**Attributes:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  The Kathara network Scenario of the device. 
 - <b>`name`</b> (str):  The name of the device. 
 - <b>`interfaces`</b> (collection.OrderedDict[int, Kathara.model.Link]):  A list of the collision domains of the device. 
 - <b>`meta`</b> (Dict[str, Any]):  Keys are meta properties name, values are meta properties values. 
 - <b>`api_object`</b> (Any):  To interact with the current Kathara Manager. 
 - <b>`fs`</b> (fs.FS):  The filesystem of the device. Contains files and configurations associated to it. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L46"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.__init__`

```python
__init__(lab: 'LabPackage.Lab', name: str, **kwargs) → None
```

Create a new instance of a Kathara device. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  The Kathara network scenario of the new device. 
 - <b>`name`</b> (str):  The name of the device. 
 - <b>`**kwargs`</b>:  Specifies the optional parameters of the device. 



**Returns:**
 None 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L85"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.add_interface`

```python
add_interface(
    link: 'LinkPackage.Link',
    number: int = None,
    mac_address: str = None
) → InterfacePackage.Interface
```

Add an interface to the device attached to the specified collision domain. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link):  The Kathara collision domain to attach. 
 - <b>`number`</b> (int):  The number of the new interface. If it is None, the first free number is selected. 
 - <b>`mac_address`</b> (str):  The MAC address of the interface. If None, a generated MAC address  is associated when the Machine is started. 



**Returns:**
 
 - <b>`Interface`</b>:  The object associated to this interface. 



**Raises:**
 
 - <b>`MachineCollisionDomainConflictError`</b>:  If the interface number specified is already used on the device. 
 - <b>`MachineCollisionDomainConflictError`</b>:  If the device is already connected to the collision domain. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L144"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.add_meta`

```python
add_meta(name: str, value: Any) → None
```

Add a meta property to the device. 



**Args:**
 
 - <b>`name`</b> (str):  The name of the property. 
 - <b>`value`</b> (Any):  The value of the property. 



**Returns:**
 
 - <b>`Optional[Any]`</b>:  Previous value if meta was already assigned, None otherwise. 



**Raises:**
 
 - <b>`MachineOptionError`</b>:  If the specified value is not valid for the specified property. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L356"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.check`

```python
check() → None
```

Sort interfaces and check if there are missing interface numbers. 



**Returns:**
  None 



**Raises:**
 
 - <b>`NonSequentialMachineInterfaceError`</b>:  If there is a missing interface number. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L733"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.copy_directory_from_path`

```python
copy_directory_from_path(src_path: str, dst_path: str) → None
```

Copy a directory from a src_path in the host filesystem into a dst_path in the fs of the device. 



**Args:**
 
 - <b>`src_path`</b> (str):  The source path of the directory to copy. 
 - <b>`dst_path`</b> (str):  The destination path on the device where to copy the directory. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L659"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.create_file_from_list`

```python
create_file_from_list(lines: List[str], dst_path: str) → None
```

Create a file from a list of strings in the device fs. If fs is None, create it in the network scenario. 



**Args:**
 
 - <b>`lines`</b> (List[str]):  The list of strings representing the content of the file to create. 
 - <b>`dst_path`</b> (str):  The absolute path of the fs where create the file. 



**Returns:**
 None 



**Raises:**
 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L696"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.create_file_from_path`

```python
create_file_from_path(src_path: str, dst_path: str) → None
```

Create a file in the device fs from an existing file on the host filesystem. If the fs is None, create it. 



**Args:**
 
 - <b>`src_path`</b> (str):  The path of the file on the host filesystem to copy in the fs object. 
 - <b>`dst_path`</b> (str):  The absolute path of the fs where create the file. 



**Returns:**
 None 



**Raises:**
 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L714"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.create_file_from_stream`

```python
create_file_from_stream(stream: Union[BinaryIO, TextIO], dst_path: str) → None
```

Create a file in the device fs from a stream. If fs is None, create it in the network scenario. 



**Args:**
 
 - <b>`stream`</b> (Union[BinaryIO, TextIO]):  The stream representing the content of the file to create. 
 - <b>`dst_path`</b> (str):  The absolute path of the fs where create the file. 



**Returns:**
 None 



**Raises:**
 
 - <b>`UnsupportedOperation`</b>:  If the stream is opened without read permissions. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L622"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.create_file_from_string`

```python
create_file_from_string(content: str, dst_path: str) → None
```

Create a file from a string in the device fs. If fs is None, create it in the network scenario. 



**Args:**
 
 - <b>`content`</b> (str):  The string representing the content of the file to create. 
 - <b>`dst_path`</b> (str):  The absolute path of the fs where create the file. 



**Returns:**
 None 



**Raises:**
 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L794"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.delete_line`

```python
delete_line(
    file_path: str,
    line_to_delete: str,
    first_occurrence: bool = False
) → int
```

Delete a specified line in a file. 



**Args:**
 
 - <b>`file_path`</b> (str):  The path of the file to delete the line. 
 - <b>`line_to_delete`</b> (str):  A string or a regex representing the line to delete. 
 - <b>`first_occurrence`</b> (bool):  Deletes only first occurrence. Default is False. 



**Returns:**
 
 - <b>`int`</b>:  Number of times the line has been deleted. 



**Raises:**
 
 - <b>`fs.errors.FileExpected`</b>:  If the path is not a file. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path does not exist. 
 - <b>`LineNotFoundError`</b>:  If the searched line is not found in the file. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L513"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L453"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_envs`

```python
get_envs() → Dict[str, Union[int, str]]
```

Get the environment variables specified for the device. 



**Returns:**
 
 - <b>`Dict[str, Union[int, str]]`</b>:  Keys are environment variables to set, values are the values to apply. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L429"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_exec_commands`

```python
get_exec_commands() → List[str]
```

Get the device exec commands. 



**Returns:**
 
 - <b>`List[str]`</b>:  The list containing the additional commands. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L477"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_image`

```python
get_image() → str
```

Get the image of the device, if defined in options or device meta. If not, use default one. 



**Returns:**
 
 - <b>`str`</b>:  The name of the device image. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L486"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L549"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_num_terms`

```python
get_num_terms() → int
```

Get the number of terminals to be opened for the device. 



**Returns:**
 
 - <b>`int`</b>:  The number of terminals to be opened. 



**Raises:**
 
 - <b>`MachineOptionError`</b>:  If the terminals number value specified is not valid. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L469"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_ports`

```python
get_ports() → Dict[Tuple[int, str], int]
```

Get the port mapping of the device. 



**Returns:**
 
 - <b>`Dict[(int, str), int]`</b>:  Keys are pairs (host port, protocol), values specifies the guest port. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L541"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_shell`

```python
get_shell() → str
```

Get the custom shell specified for the device. 



**Returns:**
 
 - <b>`str`</b>:  The path of the custom shell specified for connecting to the device. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L445"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_sysctls`

```python
get_sysctls() → Dict[str, Union[int, str]]
```

Get the sysctls specified for the device. 



**Returns:**
 
 - <b>`Dict[str, Union[int, str]]`</b>:  Keys contain the sysctls to set, values are the values to apply. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L461"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_ulimits`

```python
get_ulimits() → Dict[str, Dict[str, int]]
```

Get the ulimits of the device. 



**Returns:**
 
 - <b>`Dict[str, Dict[str, int]]`</b>:  A dictionary containing ulimits of the device. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L575"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.get_volumes`

```python
get_volumes() → dict[str, dict[str, str]]
```

Get the paths of the additional volumes mounted on the device. 



**Returns:**
 
 - <b>`dict[str, dict[str, str]]`</b>:  The paths of the additional volumes mounted on the device.  Keys represent the paths on the host, while values represent the paths on the device. 



**Raises:**
 
 - <b>`MountDeniedError`</b>:  If the device cannot mount volumes. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L437"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.is_bridged`

```python
is_bridged() → bool
```

Return True if the device is bridged, else return False. 



**Returns:**
 
 - <b>`bool`</b>:  True if the device is bridged, else False. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L599"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L420"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.is_privileged`

```python
is_privileged() → bool
```

Return True if the device is privileged, else return False. 



**Returns:**
 
 - <b>`bool`</b>:  True if the device is privileged, else False. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L381"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.pack_data`

```python
pack_data() → Optional[bytes]
```

Pack machine data into a .tar.gz file and returns the tar content as a byte array. 

While packing files, it also applies the win2linux patch in order to remove UTF-8 BOM. 



**Returns:**
 
 - <b>`bytes`</b>:  the tar content. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L119"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L677"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.update_file_from_list`

```python
update_file_from_list(lines: List[str], dst_path: str) → None
```

Update a file in the fs object from a list of strings. 



**Args:**
 
 - <b>`lines`</b> (List[str]):  The list of strings representing the content for updating the file. 
 - <b>`dst_path`</b> (str):  The absolute path on the fs of the file to upload. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found in the fs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L640"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.update_file_from_string`

```python
update_file_from_string(content: str, dst_path: str) → None
```

Update a file in the fs object from a string. 



**Args:**
 
 - <b>`content`</b> (str):  The string representing the content for updating the file. 
 - <b>`dst_path`</b> (str):  The absolute path on the fs of the file to update. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found in the fs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L293"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L771"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.write_line_after`

```python
write_line_after(
    file_path: str,
    line_to_add: str,
    searched_line: str,
    first_occurrence: bool = False
) → int
```

Write a new line after a specific line in a file. 



**Args:**
 
 - <b>`file_path`</b> (str):  The path of the file to add the new line. 
 - <b>`line_to_add`</b> (str):  The new line to add after the searched line. 
 - <b>`searched_line`</b> (str):  A string or a regex representing the searched line. 
 - <b>`first_occurrence`</b> (bool):  Inserts line only after the first occurrence. Default is False. 



**Returns:**
 
 - <b>`int`</b>:  Number of times the line has been added. 



**Raises:**
 
 - <b>`fs.errors.FileExpected`</b>:  If the path is not a file. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path does not exist. 
 - <b>`LineNotFoundError`</b>:  If the searched line is not found in the file. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Machine.py#L748"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Machine.write_line_before`

```python
write_line_before(
    file_path: str,
    line_to_add: str,
    searched_line: str,
    first_occurrence: bool = False
) → int
```

Write a new line before a specific line in a file. 



**Args:**
 
 - <b>`file_path`</b> (str):  The path of the file to add the new line. 
 - <b>`line_to_add`</b> (str):  The new line to add before the searched line. 
 - <b>`searched_line`</b> (str):  A string or a regex representing the searched line. 
 - <b>`first_occurrence`</b> (bool):  Inserts line only before the first occurrence. Default is False. 



**Returns:**
 
 - <b>`int`</b>:  Number of times the line has been added. 



**Raises:**
 
 - <b>`fs.errors.FileExpected`</b>:  If the path is not a file. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path does not exist. 
 - <b>`LineNotFoundError`</b>:  If the searched line is not found in the file. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
