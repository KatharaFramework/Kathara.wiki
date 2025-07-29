<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/LabFilesystemMixin.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.foundation.model.LabFilesystemMixin`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/LabFilesystemMixin.py#L9"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `LabFilesystemMixin`
Abstraction to manage filesystems of network scenarios. 



**Attributes:**
 
 - <b>`fs`</b> (FS):  An object referencing a filesystem. Can be both real OS or a memory fs. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/LabFilesystemMixin.py#L16"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `LabFilesystemMixin.__init__`

```python
__init__()
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/LabFilesystemMixin.py#L34"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `LabFilesystemMixin.create_startup_file_from_list`

```python
create_startup_file_from_list(
    machine: 'MachinePackage.Machine',
    commands: List[str]
) → None
```

Create the startup file for the specified device from a list of strings. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  The device to create the startup file for. 
 - <b>`commands`</b> (str):  The startup commands for the device. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/LabFilesystemMixin.py#L49"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `LabFilesystemMixin.create_startup_file_from_path`

```python
create_startup_file_from_path(
    machine: 'MachinePackage.Machine',
    src_path: str
) → None
```

Create the startup file for the specified device from an existing file on the host filesystem. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  The device to create the startup file for. 
 - <b>`src_path`</b> (str):  The path of the file on the host filesystem to copy. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/LabFilesystemMixin.py#L64"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `LabFilesystemMixin.create_startup_file_from_stream`

```python
create_startup_file_from_stream(
    machine: 'MachinePackage.Machine',
    stream: typing.BinaryIO | typing.TextIO
) → None
```

Create the startup file for a device from a stream. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  The device to create the startup file for. 
 - <b>`stream`</b> (Union[BinaryIO, TextIO]):  The stream representing the content of the file to create. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`UnsupportedOperation`</b>:  If the stream is opened without read permissions. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/LabFilesystemMixin.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `LabFilesystemMixin.create_startup_file_from_string`

```python
create_startup_file_from_string(
    machine: 'MachinePackage.Machine',
    commands_string: str
) → None
```

Create the startup file for the specified device from a string. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  The device to create the startup file for. 
 - <b>`commands_string`</b> (str):  The startup commands for the device. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/LabFilesystemMixin.py#L95"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `LabFilesystemMixin.update_startup_file_from_list`

```python
update_startup_file_from_list(
    machine: 'MachinePackage.Machine',
    commands: List[str]
) → None
```

Append the commands to the startup file for the specified device. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  The device to update the startup file for. 
 - <b>`commands`</b> (str):  The startup commands to append to the device. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/LabFilesystemMixin.py#L80"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `LabFilesystemMixin.update_startup_file_from_string`

```python
update_startup_file_from_string(
    machine: 'MachinePackage.Machine',
    commands_string: str
) → None
```

Append the command_string to the startup file for the specified device. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  The device to update the startup file for. 
 - <b>`commands_string`</b> (str):  The startup commands to add to the device. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
