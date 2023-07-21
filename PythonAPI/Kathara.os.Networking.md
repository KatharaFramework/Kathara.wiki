<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/os/Networking.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.os.Networking`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/os/Networking.py#L8"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Networking`
Class responsible for managing ExternalLink objects attaching Kathara collision domain to host interfaces. 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/os/Networking.py#L79"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Networking.attach_interface_to_bridge`

```python
attach_interface_to_bridge(interface_index: int, bridge_name: str) → None
```

Attach an interface to the bridge. 



**Args:**
 
 - <b>`interface_index`</b> (int):  The interface index of the interface to attach. 
 - <b>`bridge_name`</b> (str):   The name of the bridge to attach to the interface. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/os/Networking.py#L140"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Networking.get_iptables_version`

```python
get_iptables_version() → str
```

Return the iptables version on a Linux host. 



**Returns:**
 
 - <b>`str`</b>:  The iptables version. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/os/Networking.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Networking.get_or_new_interface`

```python
get_or_new_interface(
    full_interface_name: str,
    vlan_interface_name: str,
    vlan_id: Optional[int] = None
) → int
```

Get or create an interface on the host. Return the OS link index. 



**Args:**
 
 - <b>`full_interface_name`</b> (str):  The name of the network interface of the host. 
 - <b>`vlan_interface_name`</b> (str):  The name of the corresponding VLAN interface (MAX 15 chars). 
 - <b>`vlan_id`</b> (Optional[int]):  The VLAN ID. If specified get or create a VLAN interface. 



**Returns:**
 
 - <b>`int`</b>:  The link index. 



**Raises:**
 
 - <b>`InterfaceNotFoundError`</b>:  If the specified interface is not found on the host machine. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/os/Networking.py#L107"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Networking.remove_interface`

```python
remove_interface(interface_name: str) → None
```

Remove an interface from the host. 



**Args:**
 
 - <b>`interface_name`</b> (str):  The name of the interface to remove. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
