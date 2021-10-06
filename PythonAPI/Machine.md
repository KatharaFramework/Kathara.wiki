<!-- markdownlint-disable -->

# <kbd>module</kbd> `Kathara.model.Machine`






---

## <kbd>class</kbd> `Machine`
A Kathara device. Contains information about the device and the API object to interact with the manager. 



**Attributes:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  The Kathara network Scenario of the device. 
 - <b>`name`</b> (str):  The name of the device. 
 - <b>`interfaces`</b> (List[Kathara.model.Link]):  A list of the collision domains of the device. 
 - <b>`meta`</b> (Dict[str, Any]):  Keys are meta properties name, values are meta properties values. 
 - <b>`startup_commands`</b> (List[str]):  A list of the command to execute at the device startup. 
 - <b>`api_object`</b> (Any):  To interact with the current Kathara manager. 
 - <b>`capabilities`</b> (List[str]):  The selected capibilities for the device. 
 - <b>`startup_path`</b> (str):  The path of the device startup file, if exists. 
 - <b>`shutdown_path`</b> (str):  The path of the device shutdown file, if exists. 
 - <b>`folder`</b> (str):  The path of the device folder, if exists. 

### <kbd>method</kbd> `__init__`

```python
__init__(lab: 'Lab', name: str, **kwargs) → None
```

Create a new instance of a Kathara device. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  The Kathara network scenario of the new device. 
 - <b>`name`</b> (str):  The name of the device. 
 - <b>`**kwargs (Dict[str, Any])`</b>:  Specifies the optional parameters of the device. 



**Returns:**
 None 




---

### <kbd>method</kbd> `add_interface`

```python
add_interface(link: 'Link', number: int = None) → None
```

Add an interface to the device attached to the specified collision domain. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link):  The Kathara collision domain to attach 
 - <b>`number`</b> (int):  the number of the new interface. If it is None, the first free number is selected. 



**Returns:**
 None 



**Raises:**
 
 - <b>`Exception`</b>:  The interface number specified is already used on the device. 

---

### <kbd>method</kbd> `add_meta`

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
 
 - <b>`MachineOptionError`</b>:  The specified value is not valid for the specified property. 

---

### <kbd>method</kbd> `check`

```python
check() → None
```

Sorts interfaces ignoring the missing positions. 



**Returns:**
  None 

---

### <kbd>method</kbd> `connect`

```python
connect(terminal_name: str) → None
```

Connect to the device with the specified terminal. 



**Args:**
 
 - <b>`terminal_name`</b> (str):  The name of the terminal to use for the connection.  The application must be correctly installed in the host system.  This option is only visible on Linux and macOS.  On Linux, options are /usr/bin/xterm, TMUX or an user-defined path.  On macOS, options are Terminal (default system terminal), iTerm or TMUX.  Default to /usr/bin/xterm on Linux and Terminal on macOS. 



**Returns:**
 None 

---

### <kbd>method</kbd> `get_cpu`

```python
get_cpu(multiplier: int = 1) → Optional[int]
```

Get the CPU limit, multiplied by a specific multiplier. User should pass a float value ranging from 0 to max user CPUs. It is took from options, or machine meta. 



**Args:**
  multiplier (int): 



**Returns:**
 
 - <b>`Optional[int]`</b>:  The CPU limit of the device. 

---

### <kbd>method</kbd> `get_image`

```python
get_image() → str
```

Get the image of the device, if defined in options or machine meta. If not use default one. 



**Returns:**
 
 - <b>`str`</b>:  The name of the device image. 

---

### <kbd>method</kbd> `get_mem`

```python
get_mem() → str
```

Get memory limit, if defined in options. If not use the value from device meta. 



**Returns:**
 
 - <b>`str`</b>:  The memory limit of the device. 

---

### <kbd>method</kbd> `get_num_terms`

```python
get_num_terms() → int
```

Get the number of terminal to be opened for the device. 



**Returns:**
 
 - <b>`int`</b>:  The number of terminal to be opened. 

---

### <kbd>method</kbd> `get_ports`

```python
get_ports() → Optional[Dict[Tuple[int, str], int]]
```

Get the port mapping of the device. 



**Returns:**
 
 - <b>`Dict[(int, str), int]`</b>:  Keys are pairs (host_port, protocol), values specifies the guest_port. 

---

### <kbd>method</kbd> `is_ipv6_enabled`

```python
is_ipv6_enabled() → bool
```

Check if ipv6 is enabled on the device. 



**Returns:**
 
 - <b>`bool`</b>:  True if it is enabled, else False. 

---

### <kbd>method</kbd> `pack_data`

```python
pack_data() → Optional[bytes]
```

Pack machine data into a .tar.gz file and returns the tar content as a byte array. While packing files, it also applies the win2linux patch in order to remove UTF-8 BOM. 



**Returns:**
 
 - <b>`bytes`</b>:  the tar content. 

---

### <kbd>method</kbd> `update_meta`

```python
update_meta(args: Dict[str, Any]) → None
```

Update the device meta. 



**Args:**
 
 - <b>`args`</b> (Dict[str, Any]):  Keys are the meta properties names, values are the updated meta properties values. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
